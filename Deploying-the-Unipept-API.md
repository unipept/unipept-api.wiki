# Deploying the Unipept API

The run sheet for putting a release on the servers. Every procedure below is meant to be followed
top to bottom, including the checks: each one exists because something once went wrong without it.

* First time on a host? [Setting up an API server](Setting-up-an-API-server)
* Moving a serving host off the old setup? [Migrating a server to the new deploy](Migrating-a-server-to-the-new-deploy)
* First time on the load balancer? [Setting up the load balancer](Setting-up-the-load-balancer)
* Something failed? [When a deploy goes wrong](When-a-deploy-goes-wrong)

## What a deploy is

A deploy replaces one binary and restarts one user unit. Nothing is built on a server and nothing
needs root.

* A **release** is the consequence of a tag. It publishes three binaries — `mmap`, `preloaded` and
  `hybrid` — plus a `SHA256SUMS` file.
* The storage backend is **compiled in**. `VARIANT` in a host's environment file names the build
  that host takes, so a restart cannot correct a wrong one.
* The service is a systemd **user** unit owned by `unipept`. That user owns `/opt/unipept-api`,
  replaces the binary and restarts its own unit. Only the first install needs root.
* The service listens above 1024. A netfilter rule sends port 80 to it, so HAProxy keeps its
  `server ...:80` lines.

| What | Where | Who runs it |
| --- | --- | --- |
| `deploy.sh` | `/opt/unipept-api/lib/deploy.sh` on each server | the `unipept` user, on that server |
| environment file | `/opt/unipept-api/etc/unipept-api.env` on each server | edited by hand |
| `rollout.sh` | `/opt/unipept-rollout/rollout.sh` on the load balancer | the operator |
| inventory and settings | `/etc/unipept-rollout/servers.conf`, `rollout.conf` | edited by hand |

The scripts live in [`.deploy/`](https://github.com/unipept/unipept-api/tree/main/.deploy) in the
repository. Their reference documentation is
[`.deploy/README.md`](https://github.com/unipept/unipept-api/blob/main/.deploy/README.md); this page
does not repeat it.

---

## 1. Cut a release

A tag is enough to publish, so the release workflow refuses a tag that is not on the default branch
or that disagrees with the workspace version.

1. Set `version` under `[workspace.package]` in `Cargo.toml` to the new number. Merge it.
2. Tag the merged commit and push the tag:

   ```bash
   git switch main && git pull
   git tag v2.6.0
   git push origin v2.6.0
   ```

3. Watch the run: `gh run watch --repo unipept/unipept-api`.
4. Confirm the release carries four assets:

   ```bash
   gh release view v2.6.0 --repo unipept/unipept-api
   ```

   Expected: `unipept-api-2.6.0-x86_64-linux-gnu-{mmap,preloaded,hybrid}` and `SHA256SUMS`.

**Stop if** the guard job failed. Nothing was built and no release exists. See
[When a deploy goes wrong](When-a-deploy-goes-wrong#the-release-workflow-refused-the-tag).

---

## 2. Full rollout to every server

Run on the **load balancer**, as the operator account. One server is updated at a time, and at most
one server is ever out of the pool.

```bash
cd /opt/unipept-rollout
```

1. **Check nothing else is running and the fleet is whole.**

   ```bash
   ./rollout.sh status
   ```

   Expected: `no rollout is running`, every server `UP` in every backend, one version and one index
   across the fleet. A server in `MAINT` or `DRAIN` here is left over from an earlier run — settle
   that first with `./rollout.sh ready`.

2. **Dry run.**

   ```bash
   ./rollout.sh --version v2.6.0 --dry-run
   ```

   It changes nothing. Read the variant of each server and confirm each answers `health=200`.

3. **Roll out.**

   ```bash
   ./rollout.sh --version v2.6.0
   ```

   It runs four phases:

   | Phase | What happens | If it fails |
   | --- | --- | --- |
   | Claim | takes the lock, downloads each variant once, reports what the fleet runs now | nothing is touched |
   | Check | every server: HAProxy state, both health routes, `deploy.sh check` with the real binary staged, one index across the fleet | every problem is reported together, nothing is drained |
   | Update | per server: drain, wait for connections to end, maintenance, install, confirm `/health` and `/health/database` over the network, return to the pool | the run stops; servers after it are never touched |
   | Finish | staging cleared everywhere, one journal line per server, mail | always runs, including on a signal |

4. **Confirm.**

   ```bash
   ./rollout.sh status
   ```

   Expected: every server `UP`, all on the new version, no rollout running. You should have one mail
   per server plus one closing mail — four for a fleet of three.

### Options worth knowing

| Flag | When |
| --- | --- |
| `--only <name>` | one server from the inventory, still drained and returned properly |
| `--dry-run` | say what would happen, change nothing |
| `--allow-downtime` | proceed when draining would leave a backend with no server UP. This is an outage; use it deliberately |
| `--allow-index-mismatch` | proceed when the fleet does not agree on an index version |
| `--inventory <path>` | a different inventory file |

### While a rollout is running

`status` and `abort` take no lock, so both work from another terminal — which is the only time
either is worth anything.

```bash
./rollout.sh status                      # which phase, which server, which pid
./rollout.sh abort                       # stop it, and wait for it to put its server back
journalctl -t unipept-rollout -f         # who deployed what, when
```

**Do not reload or restart HAProxy during a rollout.** `set server ... state` is a runtime change
and this HAProxy has no `server-state-file`, so a reload returns a draining server to rotation
mid-restart. The lock file is the signal that a run is in progress.

---

## 3. Deploy on one server by hand

Run **on that server**, as the `unipept` user. Nothing here needs root.

```bash
sudo -iu unipept
/opt/unipept-api/lib/deploy.sh check
/opt/unipept-api/lib/deploy.sh deploy --version v2.6.0
/opt/unipept-api/lib/deploy.sh status
```

`check` collects every problem in one pass instead of stopping at the first, and prints
`variant=`, `port=`, `index_version=` and `ready_timeout=` for the caller. A host that is not ready
installs nothing.

`deploy` downloads the asset for this host's `VARIANT`, verifies it against `SHA256SUMS`, keeps the
running binary as `unipept-api.previous`, swaps, restarts and waits for `/health` on
`127.0.0.1:$PORT`. **A deploy that does not come back healthy rolls itself back.**

| Flag | When |
| --- | --- |
| `--variant <name>` | depart from `VARIANT` in the environment file, once |
| `--from <path>` | install a binary already on disk; `SHA256SUMS` must sit beside it |
| `--timeout <seconds>` | depart from this host's `READY_TIMEOUT` |
| `--no-rollback` | report the failure instead of rolling back. This is what the rollout passes |

**This path does not touch HAProxy.** The server keeps taking traffic while it restarts. To update
one server without serving errors, run it from the load balancer instead:

```bash
./rollout.sh --version v2.6.0 --only patty
```

---

## 4. Roll back

**One server**, on that server:

```bash
/opt/unipept-api/lib/deploy.sh rollback
```

It keeps the binary in place as `unipept-api.failed`, puts `unipept-api.previous` back, restarts and
waits for `/health`. `.previous` is only removed once it serves.

**A whole fleet** back to an earlier release is an ordinary rollout of the older tag:

```bash
./rollout.sh --version v2.5.3
```

A rollout that fails mid-update already rolls that server back on its own, and returns it to the
pool if it comes back healthy — it is serving a version that was known good, so holding it out would
cost capacity for nothing.

---

## 5. Switch to a new index

The index is a host setting, not something a release carries.

1. Build or copy the index. See
   [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array)
   in the `unipept-index` wiki. All the files have to be present; the API will not start otherwise.
2. Make the directory readable by `unipept`, and keep it **out of `/home`** — the unit sets
   `ProtectHome=yes`, so an index there is readable now and gone the moment systemd starts the
   service.
3. On **every** server, edit `/opt/unipept-api/etc/unipept-api.env`:
   * `INDEX_LOCATION` to the new path.
   * `VARIANT`, if the new index no longer fits the host's memory for the build it takes.
   * `READY_TIMEOUT`, if the host now needs longer to answer `/health` after a restart.
4. Confirm each host reads it:

   ```bash
   /opt/unipept-api/lib/deploy.sh check      # read index_version= in the output
   ```

5. Roll out to pick it up. The current release is fine — the point is the restart:

   ```bash
   ./rollout.sh --version v2.6.0
   ```

Change the path on **every** server before you start. Preflight refuses a fleet that does not agree
on an index version, and `--allow-index-mismatch` is the deliberate override.

---

## 6. Day-to-day

```bash
# on a server, as unipept
journalctl --user -u unipept-api -f
/opt/unipept-api/lib/deploy.sh status

# on a server, as root — a user unit's entries are not under -u
journalctl -f _SYSTEMD_USER_UNIT=unipept-api.service

# on the load balancer
/opt/unipept-rollout/rollout.sh status
journalctl -t unipept-rollout
```

One request is one line. A health check that passes is not logged: a load balancer polling `/health`
and `/health/database` on every server every couple of seconds is tens of thousands of lines a day
that nobody reads. `RUST_LOG` in the environment file sets the filter.

The service unit itself is never edited on a host. It is
[`.deploy/server/unipept-api.service`](https://github.com/unipept/unipept-api/blob/main/.deploy/server/unipept-api.service)
in the repository, and re-running the server install is how a host takes a new copy.

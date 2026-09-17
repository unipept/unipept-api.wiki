# When a deploy goes wrong

Symptom, what it means, what to do. The messages below are the ones the scripts actually print.

Two commands answer most questions:

```bash
/opt/unipept-rollout/rollout.sh status          # on the load balancer: the fleet, and any run in progress
/opt/unipept-api/lib/deploy.sh status           # on a server, as unipept: version, previous, variant, active
```

## First: is the fleet serving?

`rollout.sh status` prints every server's HAProxy state. Read it before anything else.

| What you see | What it means |
| --- | --- |
| every server `UP`, no rollout running | the fleet is fine. Whatever failed, failed safely |
| one server `MAINT` or `DRAIN`, a rollout running | expected. That is the server being updated |
| one server `MAINT` or `DRAIN`, no rollout running | a run stopped part way. Go to [a server is out of the pool](#a-server-is-out-of-the-pool) |
| several servers out | a run was killed hard, or someone used `haproxy.sh` by hand. Same procedure, per server |

A rollout stops at the first failure, so **the servers after it were never touched**. The fleet is
serving, on a mix of versions, and rolling out again is how that is put right.

---

## A server is out of the pool

The one path back in:

```bash
/opt/unipept-rollout/rollout.sh ready            # everything that can come back
/opt/unipept-rollout/rollout.sh ready rick       # or just the one
```

It holds each server to answering **both** `/health` and `/health/database` before returning it.

> **Do not use `haproxy.sh ready` by hand.** It skips that check and can return a server for
> database traffic it cannot serve. The failure mail names it as a fallback; `rollout.sh ready` is
> the command to reach for.

If it reports `still out`, that server does not answer both routes. Go to the server:

```bash
/opt/unipept-api/lib/deploy.sh status
journalctl --user -u unipept-api -n 50
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:$PORT/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:$PORT/health/database
```

`/health` 200 and `/health/database` 503 means the API is fine and its OpenSearch is not. Fix
OpenSearch; nothing about the deploy is wrong.

---

## A rollout is stuck, or has to stop

```bash
/opt/unipept-rollout/rollout.sh status           # which phase, which server, which pid
/opt/unipept-rollout/rollout.sh abort            # stop it, and wait for it to put its server back
```

`abort` signals the run and its children, then waits until the lock is free — the run's own handlers
put its server back. Ctrl-C from another terminal cannot do this; the signal has to reach that
process.

A long wait is not always a stuck run. A host reading a preloaded index off a spinning disk can take
many minutes to answer `/health`, which is what its own `READY_TIMEOUT` is for.

| Message | What to do |
| --- | --- |
| `another rollout holds /tmp/unipept-rollout.lock` | someone else is rolling out. `status` says who and what |
| `a rollout holds the lock but wrote no state file` | a run from an older script, or one killed at the worst moment. Find it with `ps` |
| `pid N is not running, but the lock is held` | the lock is stale. Find the process with `ps`; if there is none, remove the lock file |
| `no rollout is running; ...state is from one that did not finish` | leftovers. Harmless. `status` below it is what that run left |
| `the rollout has not stopped after 120s` | it is inside a deploy that has not returned. Check `status`, then the server itself |

---

## Preflight stopped the run

`N preflight problem(s); nothing was touched`. Every problem in the fleet is reported together, and
nothing was drained or installed. Fix them all, then run again.

| Message | Cause | Fix |
| --- | --- | --- |
| `preflight: <name> is <state>` | the server is not UP in every backend it names | `rollout.sh ready`, or find out why HAProxy marked it down |
| `preflight: <name> does not answer /health` | the service is down there | `deploy.sh status` and the journal on that host |
| `preflight: <name> does not answer /health/database` | OpenSearch on that host | fix OpenSearch |
| `preflight: could not reach <name> over ssh` | key, account or network | `ssh unipept@host true` as the operator |
| `preflight: <name> is not ready:` followed by `check:` lines | see [check reported a problem](#check-reported-a-problem) | fix on that host |
| `the fleet does not agree on an index: ...` | `INDEX_LOCATION` differs across hosts | change it everywhere, or pass `--allow-index-mismatch` |
| `cannot reach <name> over ssh as unipept` | phase 0, before preflight | as above |
| `<name> reports no variant` | `VARIANT` missing or unreadable in that host's environment file | set it |

## `check` reported a problem

`deploy.sh check` collects every problem in one pass. The common ones:

| Message | Fix |
| --- | --- |
| `no /run/user/N; enable lingering for unipept` | `sudo loginctl enable-linger unipept` |
| `VARIANT is not set` / `VARIANT is 'x'` | set `mmap`, `preloaded` or `hybrid` |
| `<path> is not a readable directory` | wrong `INDEX_LOCATION`, or permissions |
| `INDEX_LOCATION is under /home, which ProtectHome=yes hides` | move the index out of `/home` |
| `<path>/<file> is missing or unreadable` | the index is incomplete. See [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array) |
| `<variant> needs N MiB resident, and this host has M MiB in total` | this host cannot hold that build. Change `VARIANT`, usually to `mmap` |
| `<variant> needs N MiB resident and M MiB is available` (warning) | the kernel has to reclaim first. Not fatal |
| `unipept-api-ports is not active` | `sudo systemctl restart unipept-api-ports` |
| `the service answers on PORT but port 80 does not reach it` | the redirect is gone or points at the old port. Re-run `.deploy/server/install.sh` |
| `READY_TIMEOUT is 'x', which is not a number of seconds` | fix it, or this host silently keeps the shared 900 |
| `/opt/unipept-api/bin has N MiB free` | free space. A swap needs room for both binaries |
| `<path> does not match its checksum` | the delivered binary is corrupt. Run the rollout again |
| `<path> does not run on this host` | wrong architecture or a missing library. Check the release assets |

## A server failed during the update

The run stops, and what happens next depends on what the server says when asked:

| Message | What happened | State |
| --- | --- | --- |
| `<name> is serving <version> after all, so only the connection failed` | the deploy worked; the ssh connection died | server is fine and back in the pool |
| `<name> is still on <version>; nothing was installed` | the deploy refused before touching anything | server is fine and back in the pool |
| `<name> was rolled back and is serving again` | the new binary did not serve; the previous one does | server is back in the pool, on the old version |
| `<name> could not be rolled back` | neither binary serves | **server is out of the pool.** Go to that host |
| `<name> answers both health routes, but the load balancer did not take it back` | HAProxy did not mark it UP in time | `rollout.sh ready <name>` |
| `<name> serves but its OpenSearch does not answer` | the API is fine | fix OpenSearch, then `rollout.sh ready <name>` |
| `<name> cannot be reached to ask what happened` | the host went away mid-deploy | **server is out of the pool.** Go to that host |

On a host that could not be rolled back:

```bash
sudo -iu unipept
/opt/unipept-api/lib/deploy.sh status
journalctl --user -u unipept-api -n 100
ls -l /opt/unipept-api/bin/
```

`unipept-api.failed` is the binary that failed and is kept for diagnosis. `unipept-api.previous` is
intact if the rollback never ran. Try `deploy.sh rollback`, or `deploy.sh deploy --version <older
tag>`, and return the server with `rollout.sh ready <name>` once it answers both routes.

## The capacity guard refused

```
<server> is the only server UP in one of all_handlers, db_handlers; draining it is an outage.
Pass --allow-downtime to accept that.
```

Draining that server would leave a backend with nothing serving. A backup counts as capacity, so
this means the rest of the fleet is already down or out of the pool. Put the others back first
(`rollout.sh ready`) and run again. `--allow-downtime` accepts the outage deliberately.

## A single-server deploy failed

| Message | What it means |
| --- | --- |
| `this host is not ready; run 'deploy.sh check' to see why` | nothing was installed |
| `deploy failed and was rolled back` | the previous binary is serving again. The failed one is `unipept-api.failed` |
| `the first binary on this host does not serve, and there is nothing to roll back to` | a first install. The service is down on purpose; read the journal |
| `the service is not serving the new binary; left in place for the caller to decide` | only with `--no-rollback`, which is what a rollout passes |
| `no previous binary at /opt/unipept-api/bin/unipept-api.previous` | nothing to roll back to. Deploy an older tag by version |
| `the previous binary is not healthy either` | the binary is not the problem. Look at the index, OpenSearch and the journal |
| `run this as unipept, not root` | `sudo -iu unipept` first. Nothing here needs root |

## The release workflow refused the tag

| Message | Fix |
| --- | --- |
| `<tag> is not on main. Merge first, then tag.` | tag a commit that is on the default branch |
| `tag <tag> does not match the workspace version <x>` | bump `version` under `[workspace.package]` in the commit you tag |

Nothing was built and no release exists. Delete the tag, correct it, and push again.

A release that built but whose assets are wrong is a separate matter: the workflow runs
`--version` on every binary it builds, so a build that cannot run never becomes a release.

## Things that look like a deploy problem and are not

* **HAProxy mails eighteen times during a rollout.** `email-alert level` is `notice` on a backend.
  Set it to `alert`. See [Setting up the load balancer](Setting-up-the-load-balancer).
* **A draining server came back mid-rollout.** Someone reloaded or restarted HAProxy. `set server
  ... state` is a runtime change and there is no `server-state-file`. Never reload during a run.
* **The fleet is on two versions.** A run stopped part way. Roll out again; that is the recovery.
* **A host takes very long to answer `/health`.** The preloaded build reads the whole index first.
  Give that host its own `READY_TIMEOUT`.
* **HAProxy still shows a server down 200 seconds after it recovered.** The backend has `fall 100`
  with a 2-second interval. This is why a rollout never uses HAProxy's view as the readiness signal.

# Migrating a server to the new deploy

A one-time procedure, once per host. It moves a server from the old setup — built from source, a
root system unit, a binary in `/usr/local/bin`, port 80 bound directly, logs in
`/var/log/unipept-api/` — to the one described in
[Deploying the Unipept API](Deploying-the-Unipept-API).

Read [Setting up an API server](Setting-up-an-API-server) first. This page is that procedure on a
host that is **already serving traffic**, which changes the order of almost every step.

---

## Three facts that set the order

**1. `server/install.sh` takes a host out of service the moment it runs.** It ends by starting
`unipept-api-ports`, which installs

```
PREROUTING -p tcp --dport 80 -m addrtype --dst-type LOCAL -j REDIRECT --to-port $PORT
```

The old service binds port 80 directly, so from that second, packets from the load balancer are
rewritten to a port nothing is listening on. The host is unreachable before a single new binary
exists. **Drain the server before you run the installer**, every time.

**2. The old and the new unit share a name.** The old one is a system unit:
`sudo systemctl status unipept-api`. The new one is a user unit:
`systemctl --user status unipept-api` as `unipept`. Both exist on the host during the migration.
Stop and disable the old one before the new one starts, or two processes hold the index.

**3. Stopping `unipept-api-ports` does not remove its rules.** It is `Type=oneshot` with
`RemainAfterExit=yes` and no `ExecStop`. Undoing the redirect takes an explicit flush — see
[Going back](#going-back).

---

## 0. Cut a release

There has to be something to deploy. Releases before the deploy work carry no binaries, so
`deploy.sh` cannot install them, and on a first install there is nothing for `rollback` to fall back
to either.

Follow [step 1 of the run sheet](Deploying-the-Unipept-API#1-cut-a-release), then confirm the
release carries all four assets. This is also the first real run of the release workflow.

## 1. Prepare the load balancer

```bash
sudo .deploy/loadbalancer/install.sh
```

It edits no HAProxy configuration. It installs the scripts, writes `/etc/unipept-rollout/`, puts you
in the `haproxy` group, and reports what a rollout would be missing — including, expectedly, that no
server has `deploy.sh` yet.

Two things to settle here:

* Put **only the backends you actually run** in `servers.conf`. The `db_handlers` split is not
  needed to migrate or to roll out; the audit will note its absence and write a fragment to `/tmp`.
  Treat that as a separate routing change.
* Make the socket usable (`mode 660`) and reload HAProxy **now**, while no rollout is running.

This also gives you `haproxy.sh` for draining, which is what the steps below use.

## 2. The first host is the backup

Migrate the backup server first. It takes no traffic while the primaries are up, so a failed install
costs nothing — the same reason a rollout updates backups last.

Confirm which server is the backup before you start; HAProxy's own `bck` field is the authority, not
the inventory file.

On that host, in this order:

1. **Drain it**, from the load balancer. A backup still serves if both primaries go down.

   ```bash
   /opt/unipept-rollout/loadbalancer/haproxy.sh drain <backends>/<server>
   /opt/unipept-rollout/loadbalancer/haproxy.sh maint <backends>/<server>
   ```

2. **Stop the old service.** Leave the old binary where it is.

   ```bash
   sudo systemctl disable --now unipept-api
   ```

3. **Install.**

   ```bash
   sudo .deploy/server/install.sh
   ```

4. **Edit** `/opt/unipept-api/etc/unipept-api.env`: `INDEX_LOCATION` to the path the old unit passed
   to `-i`, `DATABASE_ADDRESS`, `PORT` above 1024, and `VARIANT=mmap` — which matches the `--mmap`
   flag the old unit ran with, so the first deploy changes the delivery and not the behaviour.

5. **Make the index readable by `unipept`.** It has been served by a root process until now, so this
   is the step most likely to stop you. It must also not be under `/home`.

6. **Check**, and fix what it names, until it is clean:

   ```bash
   sudo -u unipept /opt/unipept-api/lib/deploy.sh check
   ```

7. **Deploy.**

   ```bash
   sudo -iu unipept
   /opt/unipept-api/lib/deploy.sh deploy --version v2.6.0
   ```

## 3. Prove it before touching a primary

On the host:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:$PORT/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:$PORT/health/database
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:80/health      # proves the redirect
journalctl --user -u unipept-api -n 50
/opt/unipept-api/lib/deploy.sh status
```

Then a real query from each endpoint family, not only the health routes.

Two checks people skip, and both matter here:

* **Reboot the host.** It is the only real test of lingering and of `unipept-api-ports` being
  enabled. A host that serves until its next reboot and then does not is the failure this catches.
* **Rehearse [going back](#going-back)**, then come forward again. Do it once, on the host where it
  costs nothing, rather than for the first time on a primary at speed.

Return it to the pool only then:

```bash
/opt/unipept-rollout/rollout.sh ready <name>
```

## 4. The second host, through the rollout

Prepare a primary exactly as in step 2 — drained, old service disabled, installed, environment file
filled in, `check` clean — but install the binary with the rollout rather than by hand:

```bash
/opt/unipept-rollout/rollout.sh --version v2.6.0 --only <name> --dry-run
/opt/unipept-rollout/rollout.sh --version v2.6.0 --only <name>
```

This is where the machinery is tested on a host that matters, with the other primary still serving.
Set `email-alert level alert` on your backends first, or the run buries you in state-change mail.

Confirm the rollout's own mail arrives. That is the path you will depend on when something fails
while nobody is watching.

## 5. The rest of the fleet

Once every host has been migrated and each one has survived a reboot, cut a second release and roll
it out normally:

```bash
/opt/unipept-rollout/rollout.sh --version v2.6.1 --dry-run
/opt/unipept-rollout/rollout.sh --version v2.6.1
```

A second release is also what makes `deploy.sh rollback` testable: on a first install there is no
previous binary to put back.

---

## Going back

Per host, to return to the old service. The redirect is the part that does not undo itself.

```bash
# 1. Stop the new service, as unipept
systemctl --user disable --now unipept-api

# 2. Stop the redirect being reapplied at boot, then remove the rules it set
sudo systemctl disable --now unipept-api-ports
sudo iptables -t nat -F UNIPEPT_API
sudo iptables -F UNIPEPT_API

# 3. Start the old service
sudo systemctl enable --now unipept-api
sudo systemctl status unipept-api
```

Step 2 is the one to remember: without the flush, port 80 still goes to a port nothing is listening
on, and the old service looks broken when it is running perfectly.

Nothing here removes `/opt/unipept-api`, so coming forward again is steps 2 and 3 in reverse.

---

## What not to do

* Do not run `server/install.sh` on a host that is still in the pool.
* Do not delete `/usr/local/bin/unipept-api` or the old unit file until the whole fleet is migrated
  and every host has survived a reboot. It is the escape hatch.
* Do not make the `db_handlers` routing split part of this work. It is a production routing change
  with its own failure modes.
* Do not reload HAProxy while a rollout holds the lock — it returns a draining server to rotation.

# Setting up an API server

Run once per host, before its first deploy. This is the only step that needs root: afterwards the
`unipept` user owns everything a deploy touches and restarts its own unit.

On a host that is **already serving traffic** on the old setup, follow
[Migrating a server to the new deploy](Migrating-a-server-to-the-new-deploy) instead. The steps
are these, in a different order, because the installer takes the host out of service the moment
it runs.

For the deploy itself, see [Deploying the Unipept API](Deploying-the-Unipept-API).

## Before you start

* Ubuntu 24.04. The release binaries are built on 24.04 and link glibc, so an older host cannot
  start them.
* An OpenSearch reachable from this host, usually its own on `localhost:9200`.
* The index directory present and readable, **not under `/home`**. See
  [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array).

## 1. Run the installer

```bash
git clone https://github.com/unipept/unipept-api.git
cd unipept-api
sudo .deploy/server/install.sh
```

It creates the `unipept` user with a login shell, creates `/opt/unipept-api/{bin,etc,lib}` owned by
that user, writes the environment file from the example if there is none, installs `deploy.sh` and
the port redirect, installs the user unit, enables lingering, and enables the service without
starting it — there is no binary until a deploy.

It installs **no binary**. `deploy.sh` does that, here and on every release after it.

Re-running it is safe, and is how a host takes an updated `deploy.sh`, unit file or redirect. The
environment file is never overwritten.

## 2. Edit the environment file

```bash
sudoedit /opt/unipept-api/etc/unipept-api.env
```

| Key | What it is |
| --- | --- |
| `INDEX_LOCATION` | index directory. Not under `/home` |
| `DATABASE_ADDRESS` | OpenSearch address, usually `http://localhost:9200` |
| `PORT` | the port the service binds, above 1024. **Not** 80 |
| `VARIANT` | `mmap`, `preloaded` or `hybrid`. The build this host takes |
| `READY_TIMEOUT` | optional. Seconds this host may take to answer `/health` after a restart |
| `RUST_LOG`, `RAYON_NUM_THREADS` | optional. Left unset means the binary's own default |

`PORT` and 80 are meant to differ. A user manager holds no capability to grant, so the service
cannot bind 80 itself; `unipept-api-ports.service` redirects 80 to `PORT` inside the host. Nothing
on the network changes, and HAProxy keeps its `server ...:80` lines. **Changing `PORT` later means
re-running `install.sh`**, so the redirect changes with it.

### Choosing `VARIANT`

The backend is compiled in, so this is a property of the host and a restart cannot correct it.

* **`mmap`** — everything memory-mapped. The safe choice, and the right one whenever the index might
  not be fully resident. Mapped pages are reclaimable; preloaded memory is not.
* **`preloaded`** — everything in owned memory. Faster, but only where the whole index is guaranteed
  resident. Under a memory ceiling it is OOM-killed.
* **`hybrid`** — only the suffix array mapped.

The reasoning and the measurements are in
[Choosing a storage backend](https://github.com/unipept/unipept-api#choosing-a-storage-backend) in
the README. `deploy.sh check` refuses a variant that cannot fit this host's RAM at all, and warns
when the kernel would have to reclaim first.

### Choosing `READY_TIMEOUT`

How long this host may take to answer `/health` after a restart. It belongs to the host because it
describes the host: one holding the preloaded build on a spinning disk reads the whole index before
it answers, and needs far longer than the rest. Unset means 900 seconds.

A long deadline is safe. The wait watches the unit as well as the port, so a binary that exits at
once is reported immediately rather than at the deadline.

## 3. Give the load balancer a key

Only if this host is rolled out to:

```bash
sudo -u unipept mkdir -p ~unipept/.ssh
sudo -u unipept tee -a ~unipept/.ssh/authorized_keys   # paste the operator's public key
sudo -u unipept chmod 700 ~unipept/.ssh
sudo -u unipept chmod 600 ~unipept/.ssh/authorized_keys
```

No sudo rule is needed. The rollout runs `deploy.sh` as this user, and that user owns everything it
changes.

## 4. Check, then deploy

```bash
sudo -u unipept /opt/unipept-api/lib/deploy.sh check
```

`install.sh` runs this for you at the end, so a first run is expected to report problems — the
values it just wrote are examples. Fix what it names and run it again.

Then the first deploy:

```bash
sudo -iu unipept
/opt/unipept-api/lib/deploy.sh deploy --version v2.6.0
/opt/unipept-api/lib/deploy.sh status
```

On a first install there is nothing to roll back to, so a binary that does not serve is reported and
left for you to look at.

## 5. Add it to the fleet

On the load balancer:

1. Add a line to `/etc/unipept-rollout/servers.conf`. The variant is deliberately absent there —
   each server names its own.
2. Add the `server` lines to **every** backend that should route to it in `haproxy.cfg`, then
   reload, outside a rollout.
3. Re-run `sudo .deploy/loadbalancer/install.sh` to audit that the new host is reachable and ready.

See [Setting up the load balancer](Setting-up-the-load-balancer).

## What the installer leaves you

```
/opt/unipept-api/bin/unipept-api            the running binary
/opt/unipept-api/bin/unipept-api.previous   the one before it, kept until the new one serves
/opt/unipept-api/bin/unipept-api.failed     one that failed, kept for diagnosis
/opt/unipept-api/etc/unipept-api.env        this host's settings, mode 0600
/opt/unipept-api/lib/deploy.sh              what the rollout calls over ssh
~unipept/.config/systemd/user/unipept-api.service
/etc/systemd/system/unipept-api-ports.service
```

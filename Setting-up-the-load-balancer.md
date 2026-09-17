# Setting up the load balancer

Run once, as root, on the HAProxy host. It prepares the host that runs rollouts.

For the rollout itself, see [Deploying the Unipept API](Deploying-the-Unipept-API).

## What it does, and does not do

It installs the scripts, writes this host's configuration outside any checkout, and then **audits**
what a rollout depends on: the admin socket, the backends HAProxy is actually running, the
health-check URIs, and whether every server in the inventory can be reached.

It never edits `haproxy.cfg`. That file holds the TLS certificates, the rate limiting and the ACLs.
Where something is missing it writes the fragment out and names the file; you apply it.

## 1. Run the installer

```bash
git clone https://github.com/unipept/unipept-api.git
cd unipept-api
sudo .deploy/loadbalancer/install.sh
```

It installs `/opt/unipept-rollout/{rollout.sh,lib.sh,loadbalancer/haproxy.sh}`, writes
`/etc/unipept-rollout/{rollout.conf,servers.conf}` from the examples if they are not there, and puts
the operator account in the `haproxy` group. Expect it to report problems on a first run: the
configuration it just wrote is an example.

Re-run it after every change below. It exits non-zero while anything is unsettled, and ends with
`this load balancer is ready` when nothing is.

## 2. Fill in the inventory

```bash
sudoedit /etc/unipept-rollout/servers.conf
```

```
# name   host              port  haproxy_backends           haproxy_server
patty    patty.ugent.be    80    all_handlers,db_handlers   patty
selma    selma.ugent.be    80    all_handlers,db_handlers   selma
rick     rick.ugent.be     80    all_handlers,db_handlers   rick
```

* `haproxy_backends` is a comma-separated list, because a server sits in every backend that routes
  to it. A drain covers all of them at once.
* `port` is what the network uses, 80, matching HAProxy's own server lines. It is not the port the
  service binds.
* The variant is deliberately absent: each server names its own, so adding a server is one edit.
* Order is the order primaries are updated in. Backups are moved to the end whatever this file says,
  read from HAProxy's own `bck` field.

## 3. Fill in the settings

```bash
sudoedit /etc/unipept-rollout/rollout.conf
```

| Key | What it is |
| --- | --- |
| `HAPROXY_SOCKET` | the admin socket. Default `/run/haproxy/haproxy.sock` |
| `SSH_USER` | the account on every API server, `unipept`. Empty lets `~/.ssh/config` decide |
| `NOTIFY_TO` | where a failure is emailed. Empty means nobody is told |
| `NOTIFY_SMTP`, `DRAIN_TIMEOUT`, `HEALTH_TIMEOUT`, `READY_TIMEOUT`, `LOCK_FILE`, `REMOTE_DEPLOY` | only to depart from the defaults |

`READY_TIMEOUT` here stands in for a server too old to report one of its own. Each server names its
own deadline in its environment file, and that is the one a rollout uses.

## 4. Open the admin socket to the operator

The socket ships as `srw------- root:haproxy`. Either run rollouts as root, or in `haproxy.cfg`
change

```
stats socket /run/haproxy/haproxy.sock mode 600 level admin
```

to

```
stats socket /run/haproxy/haproxy.sock mode 660 level admin
```

and reload. The installer reports the current mode and the exact line to change.

**Reload now, not during a rollout** — a reload returns a draining server to rotation.

## 5. Apply the HAProxy fragment, if one was written

When a backend the inventory expects is not running, the installer writes the configuration to add
to `/tmp/unipept-haproxy-fragment.cfg` and names it. It covers the ACLs that route the
database-backed endpoints to their own backend, and the `db_handlers` backend itself:

```
    acl needs_database path_beg /api/v1/pept2prot /api/v2/pept2prot
    acl needs_database path_beg /api/v1/protinfo /api/v2/protinfo
    acl needs_database path_beg /private_api/proteins
    use_backend db_handlers if valid_path needs_database
```

The point of the split is that a server whose OpenSearch is down stops receiving those requests
while it keeps serving everything the index alone can answer.

The installer also checks the health routes: `all_handlers` must check `/health` and `db_handlers`
`/health/database`.

## 6. Set the mail level on every backend

```
email-alert level alert
```

on **every** backend that has an `email-alert` block. At `notice`, HAProxy mails a rollout's own
drain, maintenance and restore — eighteen messages for a fleet of three, none of them about the
release. `alert` keeps a failed health check, and an empty backend is `emerg`.

`rollout.sh` mails what a rollout did: one message per server as it comes back, one when the run is
done, and one more for a failure.

Nothing in `.deploy/` edits `haproxy.cfg`, so set this yourself and reload outside a rollout.

## 7. Confirm

```bash
sudo .deploy/loadbalancer/install.sh          # expect: this load balancer is ready
/opt/unipept-rollout/rollout.sh status
/opt/unipept-rollout/rollout.sh --version v2.6.0 --dry-run
```

## Keeping it up to date

The installed copies are snapshots. After a change to `.deploy/` lands on `main`, pull the checkout
and re-run the installer here, and re-run `.deploy/server/install.sh` on each server. Your
`servers.conf` and `rollout.conf` are kept.

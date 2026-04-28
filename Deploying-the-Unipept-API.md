# Updating the Unipept API

This guide walks through the full process of updating the `unipept-api` service on a production server, from pulling the latest source code to restarting the running service.

---

## Prerequisites

- Make sure the Rust toolchain is installed (`rustup`, stable channel)
- Make sure `git` is installed
- Make sure the new index data is already available at its mount path (e.g. `/mnt/data/uniprot-2025-04` or `/mnt/ssd/uniprot-2025-04`). If this data is not yet present, you can follow the steps at [Building the suffix array](https://github.com/unipept/unipept-index/wiki/Building-the-suffix-array) section of the [unipept-index](https://github.com/unipept/unipept-index) repository. Make sure to follow all the listed steps before proceeding. The API will not be able to start when there are files missing..
- Make sure the `unipept-api` repository is installed. Use `git clone https://github.com/unipept/unipept-api.git` if this is not yet the case

## Updating the service

1. Get the latest source code by using `git pull` or by selecting the correct branch (`git checkout <branch>` or `git switch <branch>`) in the `unipept-api` repository.

2. Build the source code. This will create a compiled binary at `target/release/unipept-api`

```bash
cargo build --release
```

3. Stop the running service

```bash
sudo systemctl stop unipept-api
```

4. Copy the new binary to the correct location `/usr/local/bin`

```bash
sudo cp target/release/unipept-api /usr/local/bin/unipept-api
```

5. Update the systemd service file with the correct command and options

First open the service file for editing:

```bash
sudo nano /etc/systemd/system/unipept-api.service
```

Then update the configuration file where necessary: 

```ini
[Unit]
Description=Unipept API Server
After=network.target opensearch.service

[Service]
ExecStart=/usr/local/bin/unipept-api \
  -i /mnt/ssd/uniprot-2025-04/suffix-array \
  -d http://localhost:9200 \
  --port 80 \
  --mmap
Restart=on-failure
LimitNOFILE=65536
StandardOutput=append:/var/log/unipept-api/api.log
StandardError=append:/var/log/unipept-api/api_error.log

[Install]
WantedBy=multi-user.target
```

**Flag reference for the ExecStart command:**

| Flag | Description |
|------|-------------|
| `-i <path>` | Path to the Unipept index data directory — **update this when switching to a new index** |
| `-d <url>` | OpenSearch server address (default port: 9200) |
| `-port <port>` | Port the API listens on |
| `-mmap` | (Optional) Enable memory-mapped file access for the index |

**Option reference for the configuration:**

| Option | Description |
|--------|-------------|
| `Restart=on-failure` | Whenever the API crashes, it will automatically restart |
| `LimitNOFILE=N` | This indicates the maximum amount of allowed file descriptors. The default is 1024, but we like this higher for stability and because of longer requests |
| `StandardOutput` | Specifies where to write the logs |
| `StandardError` | Specifies where to write the error logs |

6. Reload and restart the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now unipept-api
```

Run `sudo systemctl status unipept-api` to verify the service started correctly.

## Basic operations to monitor the API service

| Action | Command |
|--------|---------|
| Start | `sudo systemctl start unipept-api` |
| Stop | `sudo systemctl stop unipept-api` |
| Restart | `sudo systemctl restart unipept-api` |
| Status | `sudo systemctl status unipept-api` |
| Check logs | `tail /var/log/unipept-api/api.log` |
| Check error logs | `tail /var/log/unipept-api/api_error.log` |

## Troubleshooting

- **Service fails to start** — inspect the logs with `journalctl -u unipept-api -n 50` to find the specific error.
- **Index not found** — verify the `-i` path in the service file matches the actual directory; run `ls /mnt/data/` or `ls /mnt/ssd/` to see available index versions.
- **Port already in use** — check which process holds the port with `sudo ss -tlnp | grep :80`.
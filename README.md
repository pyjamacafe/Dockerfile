# Dockerfile

## Build
```
docker build --platform linux/amd64,linux/arm64 -t pyjamacafe/sandbox .
```

## Run
```bash
docker run -it --rm -p 127.0.0.1:2222:22 pyjamacafe/sandbox:latest
```

To run in detached SSH-only mode:
```bash
docker run -d --rm -p 127.0.0.1:2222:22 pyjamacafe/sandbox:latest sudo /usr/sbin/sshd -D -e
```

## Test Locally

Create a container named `lab`, publish SSH on `127.0.0.1:2222`, and map the container `workspace` to `~/Downloads/workspace` on your local machine:
```bash
docker run -it -p 127.0.0.1:2222:22 -v ~/Downloads/workspace:/home/pyjamacafe/workspace --name lab pyjamacafe/sandbox
```

If an older `lab` container already exists, remove it first before recreating it (files inside `~/Downloads/workspace` are preserved):
```bash
docker rm -f lab
```

Starting Docker
```bash
docker start lab
```

Attach to the container
```bash
docker attach lab
```

## SSH

`sshd` starts automatically with password and keyboard-interactive authentication enabled (password for both `pyjamacafe` and `root` is `pj`). Connect over the published localhost port:
```bash
ssh -p 2222 pyjamacafe@127.0.0.1
```

> Note: On macOS, connect via `127.0.0.1:2222` rather than the container's `172.17.x.x` bridge IP printed in the welcome banner, which isn't directly routable from the host. Port forwarding is bound to `127.0.0.1` so the default sandbox password isn't exposed on your network.

## Cursor Cloud specific instructions

### Overview

This is a Docker/Kubernetes tutorial repository ("metacoding") with 8 progressive exercises (ex01–ex08). There is no application source code to lint, test, or build in the traditional sense — all exercises run inside Docker containers.

### Prerequisites

- **Docker Engine** and **Docker Compose plugin** must be installed and running.
- This VM runs Docker-in-Docker and requires `fuse-overlayfs` storage driver and `iptables-legacy`. See the setup steps below if Docker is not yet configured.

### Starting Docker daemon

```bash
sudo dockerd &
```

Wait a few seconds, then verify with `docker info`.

If the socket has permission issues, run:
```bash
sudo chmod 666 /var/run/docker.sock
```

### Running exercises

Each exercise directory (`ex01`–`ex08`) has its own `README.md` with run instructions.

- **ex01–ex05**: Individual `docker build` + `docker run` commands (see each README).
- **ex06**: `cd ex06 && docker compose up -d --build` — Nginx load balancer with two apps.
- **ex07**: `cd ex07 && docker compose up -d --build` — Spring Boot + MySQL + Nginx frontend (requires internet for `git clone` during build).
- **ex08**: Requires Minikube/kubectl (Kubernetes deployment, not tested in this environment).

### Known caveats

- **`host.docker.internal` not available**: The ex06 load balancer (`lb`) container uses `host.docker.internal` which is not natively available on Linux Docker Engine (it's a Docker Desktop feature). The `lb` container will fail to start, but the individual app containers (app1, app2) work fine on their mapped ports.
- **ex07 backend build**: The backend Dockerfile clones from `https://github.com/metacoding-10-linux-docker/backend-server` at build time. This requires internet access and the GitHub repo must be available.
- **No linting/testing/building**: This repo has no package managers, no test suites, and no linting configuration. The "build" step is `docker build` for each exercise.

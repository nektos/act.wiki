You can use different container engine that is compatible with Docker Engine API, by setting `DOCKER_HOST` environment variable to custom socket path.

Example how to use `podman` with `act` using `sh` shell

```shell
DOCKER_HOST=unix:///var/run/podman/podman.sock act ...
```

or

```shell
export DOCKER_HOST=unix:///var/run/podman/podman.sock
act ...
```
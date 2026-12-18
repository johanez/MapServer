# Development container

The `.devcontainer` directory provides a development environment for building
and testing MapServer with Docker Compose.

## Configure package mirrors

The Docker image uses an APT and Python package mirror.
Copy `.env.example` to `.env` and set the base URL and repository names for
your environment:

```sh
cp .devcontainer/.env.example .devcontainer/.env
```

`.env` is ignored by Git and excluded from the Docker build context. The same
variables can be supplied through the shell environment instead. Compose
passes them to the Dockerfile as build arguments.

`REPO_URL` is the base path: APT sources append `APT_REPOSITORY`, while the
Python index uses `/api/pypi/PYPI_REPOSITORY/simple`.

Configure credentials in `.devcontainer/.netrc` using the host from `REPO_URL`:

```sh
cp .devcontainer/.netrc.example .devcontainer/.netrc
chmod 600 .devcontainer/.netrc
```

Replace the example host, username, and token. `.netrc` is ignored by Git and
excluded from the Docker build context. Compose supplies it as a temporary
BuildKit secret and mounts it into the container at `/run/secrets/netrc`;
credentials are not copied into the image.

To run the Ubuntu CI setup script in the container:

```sh
docker compose --env-file .devcontainer/.env \
  -f .devcontainer/docker-compose.yml run --build --rm --user root \
  -e WORK_DIR=/workspace \
  -e WITH_ASAN=false \
  -e WITH_COVERAGE=true \
  mapserver-dev bash /workspace/.github/workflows/start.sh
```

For the AddressSanitizer job, set `WITH_ASAN=true` and `WITH_COVERAGE=false`.

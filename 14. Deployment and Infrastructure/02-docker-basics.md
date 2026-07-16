# Docker Basics

## 1. What Docker Is

Docker is a toolchain and platform for building container images, distributing them through registries, and running containers.

Docker made Linux container mechanisms accessible through:

- Dockerfile image builds
- Image/container CLI and API
- Local container engine
- Registry workflow
- Networks and volumes
- Docker Compose for multi-container development

Container standards and runtimes exist beyond Docker. Kubernetes no longer requires the Docker Engine as its node runtime, but Docker-built OCI-compatible images can run on Kubernetes and other platforms.

## 2. Problem It Solves

Without a standard build/run workflow:

- Developers manually install conflicting dependencies.
- Servers drift from documented setup.
- Deployment scripts mutate live hosts.
- Reproducing a production runtime is difficult.
- Packaging differs across CI and environments.

Docker converts application setup into a versioned image recipe and a repeatable runtime command.

## 3. Core Objects

| Object | Meaning |
|---|---|
| Dockerfile | Declarative instructions used to build an image |
| Image | Immutable layered application package |
| Container | Running instance of an image |
| Registry | Service that stores/distributes images |
| Repository | Named image collection in a registry |
| Tag | Mutable human-readable reference such as `1.4.2` |
| Digest | Content-addressed immutable image identity |
| Volume | Runtime-managed persistent data |
| Network | Connectivity/isolation between containers |
| Compose file | Multi-container application definition |

## 4. Build, Ship, Run Flow

~~~mermaid
flowchart LR
    SRC["Source + Dockerfile"] -->|"docker build"| IMG["Local image"]
    IMG -->|"tag / push"| REG[("Registry")]
    REG -->|"pull by digest"| HOST["Docker host"]
    HOST -->|"docker run"| C["Container"]
~~~

Typical commands:

~~~bash
docker build -t orders:1.4.2 .
docker run --rm -p 8080:8080 orders:1.4.2
docker tag orders:1.4.2 registry.example/orders:1.4.2
docker push registry.example/orders:1.4.2
~~~

Production systems normally let CI build/push and an orchestrator run the image.

## 5. Dockerfile Mental Model

Each build instruction creates image metadata and often a filesystem layer. Docker reuses cached layers when the instruction and its inputs have not changed.

Order instructions from least frequently changed to most frequently changed:

~~~text
base/runtime
dependency manifests
dependency installation
application source
build
runtime metadata
~~~

This lets source changes reuse expensive dependency layers.

## 6. Node.js Multi-Stage Example

~~~dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:22-bookworm-slim AS runtime
ENV NODE_ENV=production
WORKDIR /app

COPY --from=build --chown=node:node /app/package.json ./
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist

USER node
EXPOSE 8080
CMD ["node", "dist/server.js"]
~~~

Benefits:

- Compiler/dev dependencies stay out of runtime stage.
- Lockfile plus `npm ci` improves repeatability.
- Application runs as non-root.
- Execution-form `CMD` preserves signal delivery better than a shell wrapper.

In stricter supply chains, pin the base image by digest and use automated updates/scanning.

## 7. Build Context and `.dockerignore`

The build context is the set of files available to `COPY`/`ADD`.

Example `.dockerignore`:

~~~text
node_modules
dist
.git
.env
coverage
npm-debug.log
Dockerfile*
compose*.yaml
~~~

Benefits:

- Faster context transfer
- Better cache behavior
- Lower chance of copying secrets or local artifacts

`.dockerignore` is not a complete secret control. Secret scanning and careful Dockerfile instructions are still required.

## 8. Layers and Cache

Bad cache order:

~~~dockerfile
COPY . .
RUN npm ci
~~~

Every source edit invalidates dependency installation.

Better:

~~~dockerfile
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
~~~

Avoid combining unrelated frequently and infrequently changed content. Also remove package-manager caches in the same layer where they are created when relevant; deleting them in a later layer may not reduce previous layer bytes.

## 9. `RUN`, `CMD`, and `ENTRYPOINT`

- `RUN`: executes during image build and creates image content.
- `CMD`: default command/arguments when a container starts.
- `ENTRYPOINT`: fixed executable that runtime arguments append/override according to form.

Prefer JSON/execution form:

~~~dockerfile
CMD ["node", "dist/server.js"]
~~~

Shell form:

~~~dockerfile
CMD node dist/server.js
~~~

starts through a shell, which can complicate signals and argument handling.

Use `ENTRYPOINT` when the image is intentionally an executable; use `CMD` for sensible defaults. Avoid clever wrapper scripts unless they use `exec`, handle signals, and have tests.

## 10. Tags and Digests

~~~text
orders:1.4.2              human release label
orders@sha256:abc...      immutable content identity
orders:latest             mutable and ambiguous
~~~

Recommended production flow:

1. Build once.
2. Generate unique tag from release/commit.
3. Scan/sign the digest.
4. Promote/deploy the digest.
5. Record digest with release metadata.

Do not rebuild the "same version" for production because the bytes and dependencies may differ.

## 11. Registries

A registry stores image manifests and layers.

Design concerns:

- Authentication and least-privilege push/pull
- Immutable tags
- Encryption
- Vulnerability scanning
- Retention/lifecycle policy
- Cross-region availability/replication
- Signing/provenance enforcement
- Garbage collection
- Rate and bandwidth limits

If the registry is unavailable, running containers continue, but new nodes, rollouts, or recovery may fail to pull images.

## 12. Running a Container

~~~bash
docker run --name orders \
  --read-only \
  --tmpfs /tmp \
  --memory 512m \
  --cpus 1.0 \
  -p 8080:8080 \
  -e LOG_LEVEL=info \
  orders:1.4.2
~~~

Meaning:

- Names the container
- Makes root filesystem read-only
- Provides writable temporary `/tmp`
- Bounds memory and CPU
- Publishes host port 8080 to container port 8080
- Injects non-secret configuration

Local `docker run` flags are not a production orchestrator design, but they expose the same runtime concerns.

## 13. Container Inspection and Operations

Useful local commands:

~~~bash
docker ps
docker logs orders
docker inspect orders
docker stats orders
docker exec -it orders sh
docker stop --time 30 orders
docker rm orders
~~~

Use `exec` as a controlled diagnostic tool, not as a deployment method. Manual fixes inside a container disappear and create untracked drift.

Production debugging should prefer logs, metrics, traces, ephemeral debug tooling, and reproducible configuration.

## 14. Port Publishing

If the app listens on `0.0.0.0:8080` inside the container:

~~~bash
docker run -p 127.0.0.1:8080:8080 orders:1.4.2
~~~

maps host loopback port 8080 to container port 8080.

Important:

- `EXPOSE` does not publish a port.
- Binding to `127.0.0.1` versus `0.0.0.0` changes host exposure.
- Publishing database/admin ports publicly is dangerous.
- Production traffic normally reaches containers through an orchestrator service/load balancer.

## 15. Docker Networks

On a user-defined bridge network, containers can communicate by name.

~~~bash
docker network create commerce
docker run -d --name db --network commerce postgres:17
docker run -d --name orders --network commerce orders:1.4.2
~~~

The application can use `db` as the hostname.

Network isolation is not complete authorization. Use database credentials, TLS where required, and network policy/firewalls in production.

## 16. Storage Options

### Writable container layer

Temporary; deleted with container.

### Named volume

Managed by Docker and persists separately:

~~~bash
docker volume create pgdata
docker run -v pgdata:/var/lib/postgresql/data postgres:17
~~~

### Bind mount

Maps a host path:

~~~bash
docker run -v "$PWD/config:/app/config:ro" orders:1.4.2
~~~

Useful for development but tightly couples to host paths/permissions.

### tmpfs

In-memory temporary filesystem for short-lived data.

Production state needs backup, placement, recovery, and concurrency design beyond creating a volume.

## 17. Docker Compose

Compose describes a local multi-container application.

~~~yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_HOST: db
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: commerce
      POSTGRES_USER: app
      POSTGRES_PASSWORD: local-only-password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d commerce"]
      interval: 5s
      timeout: 3s
      retries: 10
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
~~~

This is a local-learning example. Do not commit real secrets, and do not assume `depends_on` replaces application retry/readiness behavior.

Compose is useful for development and integration tests. It is not Kubernetes and does not model every production failure.

## 18. Configuration and Secrets

Configuration can enter through:

- Environment variables
- Command-line arguments
- Read-only mounted files
- Runtime configuration service

Do not:

- Bake environment-specific config into the image.
- Put secret values in Dockerfile `ENV` or `ARG`.
- Copy `.env` or credentials into layers.
- Pass secrets where command history/logging exposes them.

BuildKit secret mounts can supply build-time credentials without intentionally storing them in image layers, but package output and logs must still be checked. Runtime secrets should come through workload identity and a secret manager/platform integration.

## 19. Resource Limits

Local Docker limits help reproduce production constraints:

~~~bash
docker run --memory 512m --cpus 1.0 orders:1.4.2
~~~

Test:

- Startup under CPU constraint
- Runtime heap within memory limit
- OOM behavior
- Signal handling
- Temporary disk growth
- Thread/process limits

A container seeing host CPU/memory does not always mean it can use all of it. Runtimes must be container-aware and configured correctly.

## 20. Logging and Health

Write logs to stdout/stderr:

~~~javascript
console.log(JSON.stringify({
  level: "info",
  event: "server_started",
  port: 8080
}));
~~~

Docker captures logs through its configured logging driver. Unbounded local log storage can fill a host; production platforms need rotation/shipping.

Dockerfile health check:

~~~dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD ["node", "dist/healthcheck.js"]
~~~

Whether a platform uses Docker image health metadata varies. Define health behavior in the actual orchestrator and keep it cheap.

## 21. Graceful Shutdown

Node.js example:

~~~javascript
let shuttingDown = false;

process.on("SIGTERM", () => {
  shuttingDown = true;
  server.close(async () => {
    await closeDatabasePool();
    process.exit(0);
  });
});

app.get("/ready", (_req, res) => {
  res.sendStatus(shuttingDown ? 503 : 200);
});
~~~

Production code also needs:

- Maximum drain deadline
- Rejection of new background work
- Queue acknowledgement semantics
- Forced exit fallback
- Tests with keep-alive and long requests

## 22. Docker Security Basics

- Use supported minimal base images.
- Pin and scan image dependencies.
- Run as non-root.
- Drop capabilities and avoid `--privileged`.
- Do not mount the Docker socket into an untrusted container.
- Prefer read-only filesystem and controlled writable paths.
- Limit CPU, memory, processes, and network.
- Use secrets/workload identity rather than embedded keys.
- Protect daemon/API access; daemon control is effectively host control.
- Sign/verify images and record provenance.

An image scan cannot detect every runtime configuration or application flaw.

## 23. Reproducible and Efficient Builds

- Pin dependency lockfiles.
- Pin or govern base image digests.
- Use multi-stage builds.
- Keep build context small.
- Order layers for stable caching.
- Use CI cache without allowing untrusted cache poisoning.
- Record build source, builder, inputs, and digest.
- Generate SBOM/provenance.
- Rebuild when base/runtime security updates arrive.

Byte-for-byte reproducibility is difficult when package repositories or timestamps vary, but the deployed digest must always be traceable to controlled inputs.

## 24. Common Mistakes

- Using `latest` in production
- Running as root without need
- Baking secrets/config into image
- Storing durable data in writable layer
- Copying local `node_modules`
- Huge build context and runtime image
- Installing dependencies without a lockfile
- No graceful signal handling
- Shell-form command swallowing signals
- Publishing every port on all interfaces
- No resource limits
- Treating Compose startup order as dependency readiness
- Patching a running container manually
- Assuming a Docker image requires Docker Engine in production

## 25. AWS Example

1. CI builds a multi-stage image.
2. Tests and scans run before push.
3. Image is pushed to Amazon ECR.
4. Release records the ECR image digest.
5. ECS or EKS deploys that digest.
6. Task/Pod role supplies workload identity.
7. Secrets are fetched/injected through an approved integration.
8. Logs and telemetry go to CloudWatch/OpenTelemetry backends.

ECR lifecycle policies manage old images, but do not delete digests still needed for rollback or disaster recovery.

## 26. Docker Checklist

- Dockerfile uses a supported, governed base.
- Lockfile and deterministic install command are used.
- Multi-stage build excludes compilers/dev dependencies from runtime.
- Build context excludes secrets and unnecessary files.
- Runtime uses non-root and minimal privileges.
- Image is scanned, has SBOM/provenance, and is promoted by digest.
- Environment config is external and secrets are not in layers.
- Ports, network exposure, and storage are explicit.
- CPU/memory and writable paths are bounded.
- PID 1 handles signals and drains within deadline.
- Logs/health work in the production orchestrator.
- Registry availability, retention, and rollback digests are planned.

## 27. Popular Interview Questions

1. **What is the difference between Docker and a container?**  
   Expected answer points: Docker is a build/distribution/runtime toolchain; container is the isolated running process concept supported by standards/runtimes.
2. **What is a Docker image?**  
   Expected answer points: immutable layered package with filesystem and metadata; containers are runtime instances.
3. **What does a Dockerfile do?**  
   Expected answer points: versioned image build recipe; instructions create layers/metadata and cache depends on instruction inputs/order.
4. **Why use a multi-stage build?**  
   Expected answer points: compile in build stage, copy only runtime outputs; smaller attack surface/size and no build tools/dev dependencies.
5. **`RUN` versus `CMD` versus `ENTRYPOINT`?**  
   Expected answer points: build-time command, runtime default, fixed executable; execution form improves signal/argument handling.
6. **Volume versus bind mount?**  
   Expected answer points: runtime-managed persistent storage versus explicit host path; portability/ownership/security trade-offs.
7. **Why avoid the `latest` tag?**  
   Expected answer points: mutable/ambiguous, mixed versions and hard rollback; deploy immutable digest/unique release tag.
8. **How does Docker build caching work?**  
   Expected answer points: reuse unchanged instruction/input layers; copy manifests/install dependencies before frequently changing source.
9. **How should secrets be used in image builds?**  
   Expected answer points: never ARG/ENV/COPY into layers; controlled ephemeral build secret and scan outputs/logs; runtime secret manager.
10. **What is Docker Compose used for?**  
    Expected answer points: local multi-container development/integration definition; not a complete production orchestration/failure model.
11. **How do you reduce Docker image risk?**  
    Expected answer points: trusted minimal base, pin, non-root, multi-stage, scan/SBOM/provenance/sign, patch and runtime least privilege.
12. **Why can mounting the Docker socket be dangerous?**  
    Expected answer points: daemon control can start privileged containers/mount host and effectively gain host control.

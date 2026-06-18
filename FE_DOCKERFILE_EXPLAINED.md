# Frontend Dockerfile — In-Depth Explanation

---

## What is the Frontend Application?

The FE is a **Flask web application** running on Python 3.12. It:
- Renders an HTML form (`index.html`) where users can submit customer data (firstName, lastName, mobileNumber, address)
- On form POST, it calls the **Backend API** (`/api/customers`) over HTTP using the `requests` library
- Displays the response message back to the user
- Sends telemetry to **Azure Application Insights** using OpenTelemetry if the connection string is set

It is a **thin presentation layer** — no database access, no business logic, just form → API call → response.

---

## The Dockerfile — Full Walkthrough

```dockerfile
FROM python:3.12.7-slim AS build
```

### Why `python:3.12.7-slim`?

- **`slim`** is a minimal Debian-based image that includes only the Python runtime and essential system libraries. It strips out documentation, test files, and optional packages.
- **Why not `alpine`?** Alpine uses `musl libc` instead of `glibc`. Many Python C-extension packages (like `pyodbc`, or even some wheels) are compiled against `glibc` and will fail to install on Alpine, requiring full recompilation. `slim` avoids that entirely.
- **Why not `python:3.12.7` (full)?** The full image is ~330MB larger than slim, includes compilers, build tools, and docs you never need at runtime.
- **Why pin `3.12.7` and not `3.12` or `latest`?** Pinning to an exact version makes the build **reproducible and deterministic**. If you use `latest`, a base image update could silently break your build or introduce a CVE that wasn't there yesterday. In CI/CD pipelines this is critical.

---

```dockerfile
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
```

### Why create a virtual environment inside Docker?

Docker already provides isolation — so why use a venv inside a container?

The reason is the **multi-stage build**. The venv at `/opt/venv` is a **self-contained, portable directory** containing all installed packages and their binaries. In the second stage you do:

```dockerfile
COPY --from=build /opt/venv /opt/venv
```

This copies **only the venv** — not the build tools, not the pip cache, not the compiler. If you installed directly into the system Python (`pip install` without a venv), there's no clean way to copy just the packages.

---

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

### Why `--no-cache-dir`?

pip by default caches downloaded wheels in `~/.cache/pip`. In Docker:
- That cache is **never reused** across builds (each `RUN` is a new layer and the cache directory is inside a throwaway build stage)
- It just wastes space in the image layer

`--no-cache-dir` tells pip to skip writing to disk, keeping the layer smaller.

### Why copy `requirements.txt` BEFORE copying the rest of the code?

Docker builds layers in order and **caches each layer**. If you copy the full app first (`COPY . .`) and then install requirements, every single code change — even a one-line change to a template — would invalidate the pip install cache and reinstall all packages from scratch.

By copying `requirements.txt` first:
- If requirements haven't changed → pip install layer is **reused from cache** (fast)
- If only app code changed → only the `COPY . .` layer and below are rebuilt

This is one of the most important Docker performance patterns.

---

```dockerfile
FROM python:3.12.7-slim AS production
```

## The Multi-Stage Build

This is the second stage — the **production image**. The `build` stage above is completely discarded after this. This is the image that actually gets pushed to ACR and deployed.

### Why multi-stage?

| What stays in the image | What gets thrown away |
|---|---|
| Python runtime | pip, setuptools |
| Installed packages (venv only) | pip download cache |
| App source code | gcc, build tools |
| gunicorn | requirements.txt |

Without multi-stage, all the build tooling and pip cache would be in the final image. A single-stage equivalent would be ~50-100MB larger and would contain unnecessary tools that increase the **attack surface** (more binaries = more potential CVEs).

---

```dockerfile
RUN groupadd -r -g 1001 appgroup && useradd -r -u 1001 -g appgroup -d /app -s /sbin/nologin appuser
```

### Why create a non-root user?

By default, Docker containers run as **root (UID 0)**. This is dangerous because:
- If the app has an RCE vulnerability, the attacker has root inside the container
- Many container security scanners (Trivy, Checkov) flag containers running as root as a HIGH/CRITICAL finding
- In Kubernetes with `runAsNonRoot: true` or a Pod Security Policy, a root container will be **rejected at admission**

`-r` = system account (no home directory entry in `/etc/passwd`, no cron jobs)  
`-s /sbin/nologin` = this user cannot log in via shell (extra hardening — even if someone escalates to this user, they can't get an interactive shell)  
`-g 1001 / -u 1001` = fixed UID/GID ensures consistent file ownership across image rebuilds

---

```dockerfile
COPY --from=build /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY . .
```

The venv is copied from the build stage. Then all app code is copied. `PATH` is updated so Python and gunicorn from the venv are found before any system Python.

---

```dockerfile
RUN rm -rf .env .env.* .git .gitignore Dockerfile \
    docker-compose* __pycache__ tests/ *.md \
    .vscode .idea 2>/dev/null || true
```

### Why clean up these files?

- **`.env` / `.env.*`** — These may contain local development secrets (DB passwords, API keys). Even if empty in CI, this is a critical security best practice. Never let `.env` files ship in a production image.
- **`.git`** — The git history can expose commit messages, previous code, and sometimes accidentally committed secrets
- **`__pycache__`** — Compiled bytecode from the developer's machine may have wrong paths or stale references
- **`tests/`** — Test code, fixtures, and test data don't belong in a production image
- **`Dockerfile`** — Reveals your build strategy to anyone who runs `docker inspect` or gets into the container
- **`.vscode / .idea`** — IDE config files, sometimes contain local environment paths

---

```dockerfile
USER appuser
ENV PORT=3000
EXPOSE ${PORT}
```

`USER appuser` switches to the non-root user. Everything after this point — including gunicorn — runs as UID 1001.

`EXPOSE 3000` is **documentation only** — it doesn't actually open a port. But it tells Docker, Azure App Service, and Kubernetes what port the app listens on. In App Service, `WEBSITES_PORT=3000` maps to this.

---

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:${PORT}/health/')" || exit 1
```

### Why a HEALTHCHECK?

Without a HEALTHCHECK, Docker and orchestrators (App Service, Kubernetes) have no way to know if the app has actually started and is responding. They assume it's healthy as soon as the process starts — but gunicorn may be starting up, or the Flask app may have crashed.

With HEALTHCHECK:
- `--interval=30s` — check every 30 seconds
- `--timeout=3s` — if the check doesn't respond within 3 seconds → fail
- `--start-period=5s` — give the app 5 seconds to boot before counting failures
- `--retries=3` — 3 consecutive failures → container marked unhealthy

Why `python -c "import urllib.request; ..."` instead of `curl`? Because `curl` is NOT installed in `python:3.12.7-slim`. Using the Python stdlib `urllib.request` means no extra package needed.

---

```dockerfile
CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:${PORT} --workers 3 --timeout 120 --access-logfile - --error-logfile - app:app"]
```

### Why gunicorn instead of `python app.py`?

Flask's built-in dev server:
- Is **single-threaded** — one request at a time
- Is **not production-grade** — Flask itself prints a warning: "Do not use the development server in a production environment"
- Has no worker process management, no graceful restarts, no request queuing

**Gunicorn** (Green Unicorn) is a production WSGI server:
- `--workers 3` — spawns 3 worker processes. Rule of thumb: `2 × CPU cores + 1`. On a 1-core container, 3 workers allows concurrent request handling
- `--bind 0.0.0.0:${PORT}` — listens on all interfaces (needed in containers)
- `--timeout 120` — kills workers that take more than 120 seconds (prevents hung processes)
- `--access-logfile -` — sends access logs to **stdout** (so Azure Log Analytics / container log drivers pick them up)
- `--error-logfile -` — sends error logs to **stdout** (same reason)
- `app:app` — tells gunicorn to import the `app` variable from the `app.py` module

### Why `sh -c` instead of exec form `["gunicorn", ...]`?

Because `${PORT}` is a shell variable. In exec form, the shell is not invoked, so `${PORT}` would be passed literally as a string. Using `sh -c` allows the shell to expand the environment variable.

---

## Security Summary

| Practice | Applied |
|---|---|
| Pinned base image version | ✅ `python:3.12.7-slim` |
| Multi-stage build (no build tools in prod) | ✅ |
| Non-root user (UID 1001) | ✅ |
| No login shell for app user | ✅ `-s /sbin/nologin` |
| No `.env` files in image | ✅ Removed in cleanup |
| No git history in image | ✅ Removed in cleanup |
| Health check defined | ✅ |
| No unnecessary packages | ✅ `slim` base + `--no-install-recommends` not needed (no apt here) |
| Production WSGI server | ✅ gunicorn |

---

## Interview / Presentation Questions & Answers

---

### Q1: Why did you use a multi-stage build?

**Answer:** To separate the build environment from the runtime environment. The build stage needs pip, setuptools, and potentially build tools to compile packages. None of that is needed at runtime. By copying only the `/opt/venv` directory to the production stage, the final image contains only what's needed to run the app — making it smaller, faster to pull, and reducing the attack surface. Without multi-stage, a single-stage build would be 50-100MB larger and expose build tooling.

---

### Q2: Why not use Alpine instead of slim?

**Answer:** Alpine uses `musl libc` which is not fully compatible with pre-compiled Python wheels that are built against `glibc`. Packages like pyodbc (used in BE) and others would fail to install or require full recompilation. `python:slim` is Debian-based, uses glibc, and works with all pre-built wheels. Alpine would save ~5MB but cause compatibility headaches — not worth it.

---

### Q3: Why run as a non-root user?

**Answer:** Security principle of least privilege. If the app is compromised via an RCE vulnerability, the attacker runs as UID 1001 with no shell, no sudo, and no write access to system directories — limiting the blast radius. It also satisfies Kubernetes Pod Security Standards (restricted profile requires non-root), and Checkov/Trivy flag root containers as HIGH severity findings.

---

### Q4: Why use gunicorn instead of Flask's dev server?

**Answer:** Flask's dev server is single-threaded and not designed for production. Gunicorn is a production-grade WSGI server that handles concurrent requests with multiple worker processes, provides graceful timeouts, and proper signal handling. With 3 workers, the app can handle 3 simultaneous requests without any waiting.

---

### Q5: How would you make this image smaller?

**Answer:** Several ways:
1. Use `--no-install-recommends` in any `apt-get` calls (already done via slim)
2. Combine `RUN` commands to reduce layer count
3. Use `.dockerignore` to prevent unnecessary files from being copied in the `COPY . .` step
4. Consider `distroless` base images (Google's minimal container images with no shell, no package manager)
5. Remove `__pycache__` files before the COPY or in a combined RUN

---

### Q6: What is the purpose of EXPOSE in the Dockerfile?

**Answer:** `EXPOSE` is purely documentation — it tells developers and tooling what port the application listens on. It does NOT actually publish the port or open a firewall rule. The actual port mapping is done at runtime by Docker (`-p 3000:3000`), Azure App Service (`WEBSITES_PORT=3000`), or Kubernetes (in the Service/Pod spec). But without `EXPOSE`, tools like Azure App Service don't know which port to probe for health checks by default.

---

### Q7: If you needed to add environment-specific config, how would you do it without baking values into the image?

**Answer:** Environment variables injected at runtime — exactly what we do. The Dockerfile never contains actual secrets or environment-specific values. All config comes in via:
- Azure App Service: `app_settings` in Terraform → injected as env vars
- Kubernetes: ConfigMaps and Secrets mounted as env vars
- Locally: `.env` file (which is deleted from the image in the cleanup step)

This follows the **12-factor app** principle: strict separation of config from code.

---

### Q8: Why is `HEALTHCHECK` important in a CI/CD pipeline?

**Answer:** Without a health check, a container that starts but immediately crashes (due to a bad config, missing env var, or startup error) would appear "running" to the orchestrator and start receiving traffic — causing errors for users. The health check ensures the orchestrator only routes traffic to containers that are actively responding. In our App Service setup, the `health_check_path = "/"` and the HEALTHCHECK both serve this purpose.

---

### Q9: What would you change about this Dockerfile for a high-traffic production setup?

**Answer:**
1. **Tune gunicorn workers**: Use `--worker-class gevent` or `--worker-class uvicorn.workers.UvicornWorker` for async handling of I/O-bound requests (like the BE API calls)
2. **Add `.dockerignore`**: Prevent `node_modules`, `tests/`, `.git` from being in the build context even before the COPY step
3. **Distroless base**: Replace `python:3.12.7-slim` with `gcr.io/distroless/python3` to eliminate the shell entirely
4. **Image signing**: Add cosign or Notation signing in the pipeline so Kubernetes can verify image authenticity before running
5. **Read-only filesystem**: Add `--read-only` and use a tmpdir for gunicorn's temp files

---

### Q10: The HEALTHCHECK uses `/health/` — does this route exist in app.py?

**Answer:** Looking at `app.py`, the only route defined is `/` (the home route). The `/health/` endpoint doesn't exist — so the health check would return a 404, which `urllib.request.urlopen` would raise as an `HTTPError`, causing the health check to fail. This is a **bug** in the current Dockerfile. It should either be `/` or a dedicated `/health` route should be added to `app.py` that returns HTTP 200. In the prod pipeline we fixed this (for AKS ingress-nginx) by changing the probe path to `/healthz`.

---

### Q11: Why do you log to stdout/stderr instead of a file?

**Answer:** The **12-factor app** principle treats logs as event streams. In containers:
- Files written inside a container are lost when the container restarts
- The log driver (Docker, Azure Log Analytics, Fluent Bit) collects from stdout/stderr automatically
- Centralized logging (Log Analytics in our case) picks up container stdout and makes it searchable
- `--access-logfile -` and `--error-logfile -` in gunicorn send everything to stdout, which Azure captures via the diagnostic settings on the App Service.

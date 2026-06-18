# Backend Dockerfile — In-Depth Explanation

---

## What is the Backend Application?

The BE is a **Flask REST API** running on Python 3.12. It:
- Exposes a `POST /api/customers` endpoint that accepts JSON (firstName, lastName, mobileNumber, address)
- Connects to **Azure SQL Server** using `pyodbc` and the Microsoft ODBC Driver 18
- Creates the `Customers` table on startup if it doesn't exist
- Reads from Azure SQL (all customers) and writes new records
- Has **CORS enabled** (`flask-cors`) so the FE can call it cross-origin
- Reads all config (DB server, database name, username, password, driver) from environment variables

This is the **data layer** of the application — the only service that touches SQL Server directly.

---

## The Dockerfile — Full Walkthrough

### Stage 1: Build

```dockerfile
FROM python:3.12.7-slim AS build
```

Same base image choice as FE. See FE_DOCKERFILE_EXPLAINED.md for the full rationale on `slim` vs `alpine` vs full. Short answer: glibc compatibility, reproducibility, reasonable size.

---

```dockerfile
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc g++ unixodbc-dev \
    && rm -rf /var/lib/apt/lists/*
```

### Why install `gcc`, `g++`, and `unixodbc-dev` in the BUILD stage?

The BE uses **`pyodbc`** (version 5.1.0) to connect to SQL Server. `pyodbc` is a Python C-extension — it's not pure Python. It contains C code that **must be compiled** when you install it via pip.

To compile C extensions, you need:
- **`gcc`** — the C compiler
- **`g++`** — the C++ compiler (pyodbc uses some C++ internally)
- **`unixodbc-dev`** — development headers (`odbc.h`, `sql.h`) that pyodbc's C code `#include`s during compilation. Without this, the compiler doesn't know the ODBC function signatures.

`--no-install-recommends` prevents apt from installing optional/recommended packages (documentation, translations, tools that aren't strictly required), keeping the layer smaller.

`rm -rf /var/lib/apt/lists/*` — after `apt-get install`, apt downloads package metadata lists to `/var/lib/apt/lists/`. These are only needed during the install, not at runtime. Removing them in the same `RUN` command reduces layer size. If you did it in a separate `RUN`, the layer with the lists would already be baked into the image history.

### Why are these ONLY in the build stage and NOT in production?

After `pip install pyodbc`, what you get is a compiled `.so` file (a shared library) — e.g., `pyodbc.cpython-312-x86_64-linux-gnu.so`. This `.so` is the **compiled output**. At runtime, Python loads this `.so` directly — it doesn't need `gcc` or the header files anymore.

This is the key insight of multi-stage builds for compiled Python packages:
```
BUILD stage:  gcc + g++ + unixodbc-dev + pip install → compiled .so in /opt/venv
PRODUCTION:   just copy /opt/venv (the .so is already compiled, headers not needed)
```

Result: gcc and g++ (each ~20-30MB) never appear in the production image.

---

```dockerfile
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

Same venv + requirements copy pattern as FE. The reason for the venv is to create a portable, copyable directory of all installed packages. See FE_DOCKERFILE_EXPLAINED.md for detailed explanation.

---

### Stage 2: Production

```dockerfile
FROM python:3.12.7-slim AS production
```

Fresh minimal image — none of the build stage's filesystem survives to here.

---

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl gnupg2 apt-transport-https unixodbc \
    && curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
        | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
    && echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-prod.gpg] \
        https://packages.microsoft.com/debian/12/prod bookworm main" \
        > /etc/apt/sources.list.d/mssql-release.list \
    && apt-get update \
    && ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18 \
    && apt-get purge -y --auto-remove curl gnupg2 apt-transport-https \
    && rm -rf /var/lib/apt/lists/*
```

This is the most complex `RUN` command in the project. Breaking it down step by step:

---

#### Step 1: `apt-get install curl gnupg2 apt-transport-https unixodbc`

- **`curl`** — needed temporarily to download Microsoft's GPG signing key
- **`gnupg2`** — needed to convert the GPG key to the binary `.gpg` format that apt expects
- **`apt-transport-https`** — allows apt to use HTTPS repositories (Microsoft's repo is HTTPS)
- **`unixodbc`** — the **ODBC runtime library** (as opposed to `unixodbc-dev` which was the headers). The compiled `pyodbc.so` links against `libodbc.so` at runtime. Without this, you'd get a `libodbc.so.2: cannot open shared object file` error when the app starts.

---

#### Step 2: Microsoft GPG Key

```bash
curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg
```

**Why is this needed?**

apt verifies package integrity using GPG signatures. Before you can install from Microsoft's APT repository, you need to trust Microsoft's signing key. Without this, apt would refuse to install packages from the Microsoft repo with "NO_PUBKEY" errors.

- `curl -fsSL` — `-f` fail on server errors, `-s` silent mode (no progress), `-S` show errors, `-L` follow redirects
- `gpg --dearmor` — Microsoft distributes their key in ASCII-armored PEM format (`-----BEGIN PGP PUBLIC KEY BLOCK-----`). `--dearmor` converts it to the binary format apt's keyring expects.
- `-o /usr/share/keyrings/microsoft-prod.gpg` — stored in the systemwide trusted keyrings directory

---

#### Step 3: Add Microsoft APT Repository

```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft-prod.gpg] \
    https://packages.microsoft.com/debian/12/prod bookworm main" \
    > /etc/apt/sources.list.d/mssql-release.list
```

This adds Microsoft's package repository as a new apt source:
- **`deb`** — binary package repository
- **`arch=amd64`** — for x86_64 systems (our containers run on amd64)
- **`signed-by=...`** — links the repo to the GPG key we just downloaded
- **`debian/12/prod`** — Debian 12 (Bookworm) — `python:3.12.7-slim` is based on Debian 12
- **`bookworm main`** — the distribution codename and component

Why Debian 12/Bookworm specifically? Because the base image `python:3.12.7-slim` is Debian 12. Using the wrong distribution (e.g., `bullseye` = Debian 11) would install the wrong package variant with potentially incompatible glibc versions.

---

#### Step 4: `ACCEPT_EULA=Y apt-get install msodbcsql18`

```bash
ACCEPT_EULA=Y apt-get install -y --no-install-recommends msodbcsql18
```

**What is `msodbcsql18`?**

The **Microsoft ODBC Driver 18 for SQL Server**. This is the actual driver that pyodbc uses to communicate with SQL Server. Without it, pyodbc can't connect to SQL Server — you'd get `[IM002] [Microsoft][ODBC Driver Manager] Data source name not found`.

**Why version 18 specifically?**
- ODBC Driver 18 is the current recommended version for Azure SQL (as of 2024)
- It supports **TLS 1.3**, **Azure Active Directory authentication**, and **Always Encrypted**
- It adds `Encrypt=yes` as a default (changed from version 17), which matches our connection string

**Why `ACCEPT_EULA=Y`?**

Microsoft ODBC Driver is **not open source** — it's proprietary Microsoft software. The installer requires you to accept Microsoft's End User License Agreement before installing. `ACCEPT_EULA=Y` is an environment variable that automatically accepts the EULA in unattended/non-interactive installs (CI/CD). Without it, the package would prompt interactively and hang forever in a Docker build.

---

#### Step 5: Purge install-only tools

```bash
apt-get purge -y --auto-remove curl gnupg2 apt-transport-https \
    && rm -rf /var/lib/apt/lists/*
```

`curl`, `gnupg2`, and `apt-transport-https` were only needed to set up the Microsoft APT repo and download the GPG key. They are not needed at runtime.

`--auto-remove` removes any packages that were installed as dependencies of the purged packages but are no longer needed by anything else.

`rm -rf /var/lib/apt/lists/*` — same as before: remove apt package lists after installation.

Why do this all in **ONE RUN command**?

Docker image layers are **immutable and additive**. If you do:
```dockerfile
RUN apt-get install curl        # Layer A: 5MB added
RUN apt-get purge curl          # Layer B: marks files as deleted
```
The final image still contains 5MB from Layer A — the "deletion" in Layer B is just a whiteout marker in the overlay filesystem. The bytes from Layer A are still there and get transferred when you pull the image.

By doing everything in **one RUN**:
```dockerfile
RUN apt-get install curl ... && curl ... && apt-get purge curl ... && rm -rf ...
```
The install, use, and purge all happen within a single layer. The final layer is the minimal size.

---

```dockerfile
RUN groupadd -r -g 1001 appgroup && \
    useradd -r -u 1001 -g appgroup -d /app -s /sbin/nologin appuser
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY . .
RUN rm -rf .env .env.* .git .gitignore Dockerfile \
    docker-compose* __pycache__ tests/ *.md .vscode .idea 2>/dev/null || true
USER appuser
```

Non-root user setup, venv copy, code copy, and cleanup — same pattern as FE. See FE_DOCKERFILE_EXPLAINED.md for full explanation.

---

```dockerfile
ENV PORT=5000
EXPOSE ${PORT}
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:${PORT}/')" || exit 1
```

### Why `--start-period=10s` vs FE's `5s`?

The BE has to:
1. Start gunicorn and all 3 worker processes
2. Each worker imports `app.py` which calls `create_tables()`
3. `create_tables()` opens a **SQL Server connection** and runs a DDL query

SQL Server connection setup (especially the first connection with TLS handshake + authentication) can take several seconds. If the health check starts too early, it'll fail before the app is even ready, cycling the container as "unhealthy".

`start-period=10s` gives the app extra time to establish its DB connection before health check failures start counting against it.

The FE only starts Flask + loads env vars → much faster, so 5s is sufficient.

The health check hits `/` (the root endpoint that returns a 200 if gunicorn is up). Unlike FE which has a `/health/` route issue, the BE root `/` is always defined.

---

```dockerfile
CMD ["sh", "-c", "gunicorn --bind 0.0.0.0:${PORT} --workers 3 --timeout 120 --access-logfile - --error-logfile - app:app"]
```

Same gunicorn configuration as FE. See FE_DOCKERFILE_EXPLAINED.md for explanation of each flag.

---

## Key Difference: What's in the Image vs What's Not

| Component | Build Stage | Production Stage | Reason |
|---|---|---|---|
| `gcc` | ✅ yes | ❌ no | Needed to compile pyodbc C extension |
| `g++` | ✅ yes | ❌ no | Needed for C++ parts of pyodbc |
| `unixodbc-dev` | ✅ yes | ❌ no | Header files for compilation only |
| `unixodbc` (runtime) | ❌ no | ✅ yes | `pyodbc.so` links against `libodbc.so` at runtime |
| `msodbcsql18` | ❌ no | ✅ yes | Driver must exist at runtime for DB connections |
| `curl` | ❌ no | ❌ purged | Only needed to download GPG key |
| `gnupg2` | ❌ no | ❌ purged | Only needed to process GPG key |
| `pyodbc.so` (compiled) | ✅ inside venv | ✅ copied from venv | Compiled in build, used in prod |

This is the **core trade-off**: the ODBC driver (~10MB) must stay in the production image because it's a runtime dependency. The compilers (~50MB combined) don't need to be.

---

## Security Summary

| Practice | Applied |
|---|---|
| Pinned base image | ✅ `python:3.12.7-slim` |
| Multi-stage build | ✅ gcc/g++ NOT in production |
| Non-root user (UID 1001) | ✅ |
| No login shell | ✅ `-s /sbin/nologin` |
| No .env in image | ✅ Removed in cleanup |
| No git history | ✅ Removed in cleanup |
| GPG-verified APT repo | ✅ Microsoft key verified before install |
| Temp tools purged after use | ✅ curl/gnupg2/apt-transport-https purged |
| All in one RUN (no fat layers) | ✅ |
| DB credentials from env vars | ✅ Never hardcoded |
| TLS-encrypted DB connection | ✅ `Encrypt=yes` in connection string |

---

## Interview / Presentation Questions & Answers

---

### Q1: Why do you need `gcc` and `g++` to install a Python package?

**Answer:** `pyodbc` is a C-extension package — it contains compiled C/C++ code that bridges Python to the ODBC interface. When you run `pip install pyodbc`, pip downloads the source distribution (sdist) and compiles it on the spot. Compilation requires a C compiler (`gcc`), C++ compiler (`g++`), and the ODBC development headers (`unixodbc-dev`). Without these, pip would fail with a "compilation error" or "command 'gcc' failed." We put them in the build stage only — the compiled `.so` file is what gets copied to production.

---

### Q2: Why is the ODBC Driver in the production stage but the compilers are not?

**Answer:** The ODBC Driver (`msodbcsql18`) is a **runtime dependency** — when the app runs and calls `pyodbc.connect(...)`, Python loads `pyodbc.so` which dynamically links to `libmsodbcsql-18.so`. If the driver isn't there, the connection fails immediately with a "driver not found" error. The compilers (`gcc`, `g++`) were only needed to compile pyodbc — their job is done once the `.so` file exists. This is the fundamental principle of multi-stage builds for native extensions: compile in stage 1, copy the output to stage 2, leave the tools behind.

---

### Q3: What is `ACCEPT_EULA=Y` and why is it needed?

**Answer:** Microsoft ODBC Driver is proprietary software with a license agreement. The apt package installer checks for this environment variable before proceeding. Without it, the installation blocks on an interactive EULA prompt that can never be answered in a non-interactive Docker build — the build would hang forever. `ACCEPT_EULA=Y` tells the installer "we accept the terms, proceed unattended." This is standard practice for any Microsoft SQL tooling in containers.

---

### Q4: Why do you purge `curl`, `gnupg2`, and `apt-transport-https` after installation?

**Answer:** These tools were only needed for a single task: download and verify Microsoft's GPG key, then add their APT repository. They have no function after that. By purging them in the same `RUN` command, they never appear as a standalone layer in the image — reducing image size and the attack surface. More importantly, `curl` is a common tool used in post-exploitation scripts (downloading payloads, exfiltrating data). Removing it means an attacker who gains code execution has one less tool available.

---

### Q5: Why does all the apt setup happen in one giant `RUN` command?

**Answer:** Docker image layers are immutable. If you install something in one `RUN` and remove it in a later `RUN`, the file still physically exists in the earlier layer — it's just hidden by a "whiteout" file. The image size doesn't actually decrease. By chaining everything with `&&` in one `RUN`, the install, use, and removal all happen atomically in a single layer. The final layer reflects only what was NOT removed. This is essential for keeping image size minimal.

---

### Q6: What happens if Microsoft changes the GPG key URL or APT repo URL?

**Answer:** The Docker build would fail at the `curl` step with an error like "404 Not Found" or "certificate verify failed." This is a known operational risk of depending on external package repositories in Dockerfiles. Mitigations include:
1. **Mirror the GPG key** in an internal artifact store (Azure Artifacts) and reference that instead
2. **Cache the base image** in ACR with the ODBC driver pre-installed — build it separately and use it as your base
3. **Pin the package version** with `msodbcsql18=18.x.x.x` so you get a specific version and can detect unexpected changes
4. Monitor the Microsoft docs page for announcements

---

### Q7: Why use ODBC Driver 18 specifically? Could you use 17?

**Answer:** ODBC Driver 18 is the current recommended version for Azure SQL Database connections. The key difference from version 17 is that **version 18 defaults to `Encrypt=yes`** whereas version 17 defaulted to `Encrypt=no`. Since our connection string explicitly sets `Encrypt=yes`, both would work, but version 18 is safer because even if `Encrypt` is accidentally omitted, the connection is still encrypted. Version 18 also supports newer TLS versions and Azure AD auth features. We chose the latest recommended production version.

---

### Q8: What is `unixodbc` vs `unixodbc-dev`? Why does production need one but not the other?

**Answer:** `unixodbc` is the **ODBC Driver Manager runtime** — a set of shared libraries (`libodbc.so`) that manage loading and calling ODBC drivers. At runtime, `pyodbc.so` dynamically links to `libodbc.so` and asks it to connect to the driver (msodbcsql18). `unixodbc-dev` is the **development package** — it contains header files (`sql.h`, `odbc.h`) that pyodbc's C source code `#include`s during compilation. Once pyodbc is compiled, the headers are no longer needed. The runtime library (`unixodbc`) must always be present.

---

### Q9: How would you handle the DB credentials securely in this setup?

**Answer:** We never hardcode credentials in the Dockerfile or app code. The flow varies by environment:
- **Dev/QA (App Service)**: Credentials are stored in Azure Key Vault. App Service has a System-Assigned Managed Identity. `app_settings` in Terraform use `@Microsoft.KeyVault(SecretUri=...)` references — App Service resolves these at startup and injects them as plain environment variables. The app just reads `os.getenv("DB_PASSWORD")`.
- **Prod (AKS)**: The Secrets Store CSI Driver (with Workload Identity OIDC federation) mounts Key Vault secrets directly into the pod's environment or as files. No credentials are ever in YAML manifests or the Docker image.

---

### Q10: What would happen if you forgot `unixodbc` in the production stage?

**Answer:** The app would start, gunicorn would load fine, but the first time a request hit any database endpoint, Python would try to import `pyodbc`, which would try to load `libodbc.so`, fail with `OSError: libodbc.so.2: cannot open shared object file: No such file or directory`, and crash the worker. All subsequent DB calls would fail with 500 errors. The health check might still pass (if it hits a non-DB endpoint), so the container would appear healthy while actually being broken for all meaningful operations.

---

### Q11: The health check hits `/` — what does the BE root endpoint return?

**Answer:** In `app.py`, the root route `/` isn't explicitly defined (looking at the code, there's no `@app.route("/")` for a simple ping). This means a GET to `/` returns a 404. `urllib.request.urlopen` raises an `HTTPError` on 404, which would cause the health check to exit 1 and mark the container as unhealthy.

A proper fix would be either:
1. Add a dedicated `@app.route("/health") def health(): return jsonify({"status": "ok"}), 200`
2. Or change the health check to hit an existing route like `/api/customers` (GET)

This is worth mentioning as a known improvement area.

---

### Q12: Why does the BE have `flask-cors` but the FE doesn't?

**Answer:** CORS (Cross-Origin Resource Sharing) is a browser security policy. When a browser loads the FE page (e.g., from `https://fe-app.azurewebsites.net`), and the FE's JavaScript makes a request to the BE (at `https://be-app.azurewebsites.net`), these are different origins. The browser blocks the response unless the BE responds with the appropriate `Access-Control-Allow-Origin` header. The BE needs `flask-cors` to set those headers. The FE doesn't make any browser-side API calls — its API calls to the BE happen **server-side** in Python (the `requests.post(...)` in `app.py`), which is not subject to CORS restrictions.

---

### Q13: How would you add connection pooling to the DB setup?

**Answer:** Currently `get_connection()` creates a new TCP connection to SQL Server on every request. Under load, this is slow (connection setup is ~100ms) and can exhaust the SQL Server connection limit. Options:
1. **`pyodbc` connection string with pool**: Add `MinPoolSize=1;MaxPoolSize=10;` to the connection string (pyodbc supports ODBC pooling)
2. **SQLAlchemy with connection pool**: Replace raw pyodbc with SQLAlchemy (`QueuePool`) which manages a pool of connections per worker
3. **External proxy**: Use Azure SQL's built-in connection proxy or PgBouncer-equivalent for SQL Server (SQL Azure has a built-in connection gateway that provides some pooling)

For a production system with real traffic, connection pooling would be one of the first optimizations to implement.

---

### Q14: How does `TrustServerCertificate=no` (or `yes`) affect security?

**Answer:** `TrustServerCertificate=no` (our default via `TRUST_CERT=no`) means the ODBC driver verifies the server's TLS certificate against trusted CAs. This prevents man-in-the-middle attacks on the database connection. For Azure SQL, the certificate is issued by DigiCert and is always valid — so setting this to `no` is correct and secure. `TrustServerCertificate=yes` is sometimes used in development with self-signed certs, but should never be used in production as it disables certificate validation entirely, making TLS encryption meaningless against MITM attacks.

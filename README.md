# Automatizacion-de-Mesa-de-Ayuda-N8N

[![CI](https://github.com/lucaGomezB/Automatizacion-de-Mesa-de-Ayuda-N8N/actions/workflows/ci.yml/badge.svg)](https://github.com/lucaGomezB/Automatizacion-de-Mesa-de-Ayuda-N8N/actions/workflows/ci.yml)

Automated help-desk incident registration for a medium-sized services organization. Incidents arrive through three parallel channels — email (IMAP), a web form (React), and phone calls (Twilio with automatic transcription) — and converge, via a self-hosted N8N orchestration workflow, into a FastAPI backend that classifies each case with a hybrid pipeline (deterministic rules → Gemini 3.6 Flash → fallback) into five canonical service sectors and persists it in PostgreSQL with full decision traceability. Low-confidence cases (Gemini confidence below 0.70, the fallback stage, or an unidentified reporter) are routed to a human review queue, and personal data is pseudonymized before reaching the LLM (Argentina's data protection law, Ley 25.326). The whole system ships as a self-contained Docker Compose stack behind a TLS reverse proxy.

**Thesis release**: document `v1.6.6`; PDF compiled at [`docs/Tesis/tesis_ultima_version.pdf`](docs/Tesis/tesis_ultima_version.pdf); tag `v1.6.6`.

---

## Local deployment

> Estimated time from a clean clone: **under 15 minutes**.
>
> For detailed procedures (backup, monitoring, updates), see
> [`docs/operational-guide.md`](docs/operational-guide.md).
> For troubleshooting common issues, see
> [`docs/troubleshooting.md`](docs/troubleshooting.md).

### First run

The stack is self-contained: it does not modify the host system configuration
(it does not touch `/etc/hosts` or DNS, it does not require `sudo`) and it only
generates development TLS certificates when they are missing.

A clean clone is brought up with **a single command**:

```bash
bash scripts/up.sh        # Linux / macOS
```

```powershell
.\scripts\up.ps1          # Windows (PowerShell)
```

```bash
make up                   # alternative if you have make installed (includes the ngrok tunnel)
```

Before running it, prepare `App/Backend/.env` **once**:

1. Copy the template:
   ```bash
   cp App/Backend/.env.example App/Backend/.env
   ```
   Windows (PowerShell): `Copy-Item App\Backend\.env.example App\Backend\.env`
2. Generate and paste the three local secrets:
   ```bash
   python -c "import secrets; print(secrets.token_urlsafe(32))"                             # JWT_SECRET_KEY
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())" # PSEUDONYMIZATION_ENCRYPTION_KEY
   python -c "import secrets; print(secrets.token_hex(32))"                                 # COST_GUARD_CALLER_HMAC_KEY
   ```
3. Obtain a `GEMINI_API_KEY` at https://aistudio.google.com/apikey and paste it.
4. Re-run the command from the start.

If the `.env` or one of those secrets is missing, the command indicates the
exact steps and **does not start any service**.

> **About the root `.env` (the stack's postgres)**: in addition to
> `App/Backend/.env`, the core stack interpolates `POSTGRES_USER`,
> `POSTGRES_PASSWORD` and `POSTGRES_DB` from the `.env` at the ROOT of the repo
> (with defaults `mesa` / `mesa_local_dev` / `mesa_de_ayuda`). That file is
> optional on a clean startup, but its value matters when the
> `mesa_local_postgres_data` volume **already exists**: the compose project name
> is fixed to `mesa_local`, and a reused volume keeps the password with which it
> was initialized (the `POSTGRES_*` variables only apply on first
> initialization). A new clone that does not define the SAME `POSTGRES_PASSWORD`
> in the root `.env` will fail to authenticate and the backend will be
> `unhealthy`. To continue an existing environment, copy the root `.env` of the
> original environment or define the original password there. To start from
> scratch, `docker compose down -v` recreates the volumes and **deletes the
> database data**.

### Prerequisites

- **Docker Engine 24+** and **Docker Compose v2** (plugin integrated into Docker Desktop)
- **Git 2.x**
- **Python 3** with **PyYAML** (needed by the cost preflight run by `scripts/up.sh` / `scripts/up.ps1`; see note below)
- **OpenSSL** (to generate the development TLS certificates)
- **curl** (for the HTTPS health checks)
- **make** (optional, only as a convenience alias)

Verify:
```bash
docker --version
docker compose version
python3 --version
python3 -c "import yaml; print('PyYAML', yaml.__version__)"
openssl version
curl --version
make --version   # optional
```

> **Note on Windows**: if `openssl` is not available on the PATH, Git for Windows includes it in `C:\Program Files\Git\usr\bin\`. The script `openssl\generate-certs.ps1` detects it automatically.

> **Note on Python and the cost preflight**: the recommended path (`scripts/up.sh` / `scripts/up.ps1`) runs `scripts/preflight/cost_readiness.py` with the host Python, and that script imports `PyYAML`. If it is missing, the preflight returns FAIL and **no service is started**. Install the preflight dependencies with `pip install -r scripts/preflight/requirements.txt` (use a virtualenv if the system requires it). Alternatives that do not require the host Python: skip the preflight with `UP_SKIP_COST_PREFLIGHT=1`, or use the manual path (`bash openssl/generate-certs.sh` and then `docker compose up -d`).

### Recommended path: a single command

The single command verifies the environment, generates the TLS certificates if
missing, brings up the stack with `docker compose up -d --build`, waits for the
services to become healthy, and validates the health endpoints over HTTPS. It
fails explicitly if `App/Backend/.env` does not exist or if `GEMINI_API_KEY`,
`PSEUDONYMIZATION_ENCRYPTION_KEY`, `JWT_SECRET_KEY` or `COST_GUARD_CALLER_HMAC_KEY`
are absent, empty, or still hold the template placeholders.

Before touching Docker, the single command runs a cost preflight: if the
preflight fails, startup is blocked and no service is started. The explicit
bypass is `UP_SKIP_COST_PREFLIGHT=1`; when used, startup continues but prints a
noticeable warning. It is a deliberate exception, not the normal path.

**Linux / macOS:**
```bash
bash scripts/up.sh
# Alternative with make (includes the ngrok tunnel; `make up-core` = stack only):
make up
```

**Windows (PowerShell):**
```powershell
.\scripts\up.ps1
# Alternative with make (includes the ngrok tunnel; `make up-core` = stack only):
make up
```

`make` is optional: the paired scripts are the source of truth and can be run
directly. On Windows, to obtain `make` use `choco install make` (requires
Chocolatey); if you do not want to install `make`, run `.\scripts\up.ps1`
directly.

#### Make targets

`make` is a shortcut over the same scripts and Docker commands:

| Target | What it does |
|--------|--------------|
| `make up` | Brings up the full stack **including the ngrok tunnel** (`scripts/up.sh` + `docker compose --profile tunnel up -d ngrok`). Requires `NGROK_AUTHTOKEN` in the root `.env`. |
| `make up-core` | Brings up only the stack (the 6 services), without tunnel. Equivalent to `bash scripts/up.sh`. |
| `make tunnel` | Brings up only the ngrok container; the stack must be up. |
| `make down` | Stops and removes the stack **including ngrok** (`docker compose --profile tunnel down`); the volumes persist. |
| `make ps` | Status and health of the services. |
| `make logs` | Follows the logs of all services (`-f`). |
| `make health` | Queries the health endpoints over HTTPS. |
| `make preflight` | Cost preflight (read-only, no Docker or network). |
| `make dry-run` / `make dry-run-email` | Local dry-run harness (see `docs/dry-run-harness.md`). |

> The ngrok tunnel **publishes the stack to the internet** through ngrok's
> reserved domain, which is why compose gates it behind the `tunnel` profile.
> `make up` includes it for convenience; if you do not want to expose the
> stack, use `make up-core`. The token is defined in `NGROK_AUTHTOKEN` of the
> root `.env` (see `.env.example`).

When finished, the command prints the access URLs and reminds you to manually
import `n8n/workflow.json` and configure its credentials in N8N (IMAP, SMTP,
operator login and the phone webhook secret). The workflow import is NOT
automatic.

The following steps describe the equivalent manual path.

### 1. Clone and configure the anti-secrets hook

```bash
git clone https://github.com/lucaGomezB/Automatizacion-de-Mesa-de-Ayuda-N8N.git
cd Automatizacion-de-Mesa-de-Ayuda-N8N

# Activate the pre-commit hook that blocks commits with credentials (required)
git config core.hooksPath .githooks
```

### 2. Configure the environment variables

```bash
cp App/Backend/.env.example App/Backend/.env
```

Edit `App/Backend/.env` and fill in:

| Variable                          | Description |
|-----------------------------------|-------------|
| `GEMINI_API_KEY`                  | Google Gemini key (obtain at [aistudio.google.com](https://aistudio.google.com/app/apikey)) |
| `PSEUDONYMIZATION_ENCRYPTION_KEY` | Fernet 32-byte key in base64url (generate with `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`) |
| `JWT_SECRET_KEY`                  | HS256 signing key for the JWT tokens (generate with `python -c "import secrets; print(secrets.token_urlsafe(32))"`) |
| `COST_GUARD_CALLER_HMAC_KEY`      | Dedicated REQUIRED key (no default) to derive the non-reversible source identifier of the cost guard events; independent of the Fernet key (generate with `python -c "import secrets; print(secrets.token_hex(32))"`). If missing, the backend does not start (`ValidationError`) |
| `DATABASE_URL`                    | Already configured in `.env.example` for compose; do not change the host |
| `COST_GUARD_SHARED_SECRET`        | REQUIRED shared secret of the reserve endpoint that n8n consumes (`POST /api/v1/cost-guard/reserve`). It is sent in the `X-Cost-Guard-Secret` header; never over the query string. In the Docker stack the single source is the root `.env` (docker-compose injects it into backend and n8n). If it is empty, the endpoint responds HTTP 401 and startup warns `cost_guard_secret_missing` |

The runtime cost guard comes **enabled by default** with a conservative default. All
its variables are optional and are overridden via `.env`:

| Variable                                    | Default     | Description |
|---------------------------------------------|-------------|-------------|
| `COST_GUARD_ENABLED`                        | `true`      | Enables paid-spend enforcement |
| `COST_GUARD_BUDGET_USD`                     | `10.0`      | GLOBAL shared budget per window (USD) |
| `COST_GUARD_BUDGET_WINDOW_SECONDS`          | `604800`    | Budget window (7 days) |
| `COST_GUARD_UNIT_COST_BACKEND_GEMINI_USD`   | `0.0005`    | ESTIMATED unit cost per incident (Gemini backend) |
| `COST_GUARD_UNIT_COST_N8N_GEMINI_USD`       | `0.0015`    | ESTIMATED unit cost per execution (n8n AI Agent) |
| `COST_GUARD_UNIT_COST_TWILIO_TRANSCRIPTION_USD` | `0.0075` | ESTIMATED unit cost per call (Twilio pre-call voice admission; STT is billed separately) |
| `COST_GUARD_UNIT_COST_BACKEND_STT_USD`     | `0.0038`    | ESTIMATED unit cost per call (backend STT, `gemini-3.5-transcribe`) |
| `COST_GUARD_RATE_LIMIT_CALLS`               | `30`        | Paid-call limit per window (global) |
| `COST_GUARD_RATE_WINDOW_SECONDS`            | `3600`      | Global rate window |
| `COST_GUARD_CALLER_RATE_LIMIT_CALLS`        | `3`         | Paid-call limit per source number |
| `COST_GUARD_CALLER_RATE_WINDOW_SECONDS`     | `3600`      | Per-source rate window |
| `COST_GUARD_DEGRADATION_POLICY`             | `deterministic_review` | `deterministic_review` or `hard_block` |
| `COST_GUARD_STORE_FAILURE_POLICY`           | `fail_closed` | `fail_closed` or `fail_open`. `fail_open` allows the paid call without a cap when the store goes down: use only deliberately. Any value other than `fail_open` is treated as `fail_closed` |
| `COST_GUARD_ALERT_ENABLED`                  | `true`      | Additional external notification (N8N webhook) of the fail-closed. The structured `cost_guard_store_unavailable` event is ALWAYS emitted |
| `TWILIO_AUTH_TOKEN`                         | (empty)     | Twilio auth token. With the token, `X-Twilio-Signature` (HMAC-SHA1) is required on the voice webhook; without the token the webhook responds 401 (fail-closed) and startup warns `cost_guard_twilio_token_missing`. Load the real value when activating the channel |

> The unit costs are configurable ESTIMATES, not exact accounting: they bound the spend with
> a deterministic cap and are tuned via `.env`. The operational detail is in
> [`docs/operational-guide.md`](docs/operational-guide.md).
>
> **Behind the Nginx proxy (Docker stack)**: the backend trusts `X-Forwarded-Proto` from the proxy
> (`FORWARDED_ALLOW_IPS`, default `*` in `docker-compose.yml`) to rebuild the public URL
> `https://…` over which Twilio computes `X-Twilio-Signature`. This is safe because port 8000 is
> not published to the host and Nginx overwrites the header. When loading `TWILIO_AUTH_TOKEN`, the
> public URL configured in Twilio must match exactly
> `https://<host>/api/v1/cost-guard/twilio/voice` (see `docs/operational-guide.md` §11.6).

> **Root `.env` (postgres and compose shared secrets)**:
> `docker-compose.yml` also interpolates `POSTGRES_USER` / `POSTGRES_PASSWORD` /
> `POSTGRES_DB` and `COST_GUARD_SHARED_SECRET` from the `.env` at the ROOT of the
> repo. Copy `.env.example` to `.env` to set them; if it does not exist, the
> defaults are used (`mesa` / `mesa_local_dev` / `mesa_de_ayuda`). With the
> project name fixed to `mesa_local`, an already-initialized
> `mesa_local_postgres_data` volume keeps its original password: see the volume
> note in "First run".

### 3. Generate the TLS certificates

The project uses an Nginx reverse proxy with TLS 1.3 for external traffic.
Before bringing up the services for the first time, generate the self-signed
certificates:

**Linux / macOS:**
```bash
bash openssl/generate-certs.sh
```

**Windows (PowerShell):**
```powershell
.\openssl\generate-certs.ps1
```

This creates `openssl/mesa.crt` and `openssl/mesa.key`. They are self-signed
certificates valid for 365 days. Re-run the script to regenerate them when they
expire (the script is idempotent).

> **Browser warning**: because it is a self-signed certificate, the browser
> will show a "Your connection is not private" warning. It is safe to click
> **Advanced → Proceed to localhost** in the local development environment.

### 4. Bring up all the services

```bash
docker compose up -d
```

Compose brings up Nginx (ports 80 and 443 — TLS proxy), PostgreSQL (5433),
the FastAPI backend and N8N (5678). PostgreSQL and N8N publish ONLY on loopback
(`127.0.0.1`): they are not reachable from the LAN. The backend and frontend do
NOT publish ports to the host: all HTTP/HTTPS traffic goes through Nginx. The
Alembic migrations are applied automatically when the backend starts.

Verify that all services are healthy:
```bash
docker compose ps
```

> **Opt-in development posture (c-62)**: the default `docker compose up -d`
> applies the hardening (loopback ports + network segmentation). For the
> development application mode (`ENVIRONMENT=development`, console logging):
>
> ```bash
> docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
> ```
>
> This override does NOT re-expose ports: it only changes the backend posture.

### 5. Verify system health

```bash
# Backend running (through the Nginx proxy over HTTPS)
curl -k https://localhost/api/v1/health

# Backend connected to the database
curl -k https://localhost/api/v1/health/db
```

Both responses must return `{"status": "ok"}`.

> **Note**: the `-k` flag (or `--insecure`) is required because the certificate
> is self-signed. In production, with a certificate from a recognized CA, it is
> not needed.

### 6. Import and activate the N8N workflow

1. Open `http://localhost:5678`. On first login N8N asks to create the owner account (email + password). They are local to that instance: they are persisted hashed in the `n8n_data` volume (`/home/node/.n8n/database.sqlite`), they are not in any `.env` nor in the repository, so store them in your password manager.
2. Import `n8n/workflow.json` (**Workflows → Import from file** over an empty workflow, or via CLI).

   > **Caution**: using "Import from File" over a workflow that is already open DUPLICATES the nodes. Import it into an empty workflow or use the CLI import documented in `docs/n8n-workflow-guide.md`: `docker exec mesa_local-n8n-1 n8n import:workflow --input=/data/Automatizacion_Mesa_de_Ayuda.json`.
3. Create the workflow's four credentials in N8N and assign them to their nodes (detail in `docs/n8n-workflow-guide.md`):
   - **IMAP** (`Mesa de Ayuda - IMAP`): Gmail, `imap.gmail.com:993` SSL, with App Password.
   - **SMTP** (`Mesa de Ayuda - SMTP`): `smtp.gmail.com:465` SSL, same App Password; assign it to the three `emailSend` nodes.
   - **Custom Auth** for the `Login operador` node: JSON `{"body": {"username": "...", "password": "..."}}` with an existing backend user.
   - **Header Auth** for the `Llamada telefonica` node: name `X-N8N-Secret`, value equal to `N8N_WEBHOOK_SECRET` of `App/Backend/.env`.

   Gemini is NOT configured in N8N: the key goes in the backend's `GEMINI_API_KEY`.
4. Activate the workflow with the toggle in the upper right

### Frontend

The React frontend comes up as part of compose and is accessed through the
Nginx proxy at `https://localhost/`. Port 3000 is not published to the host;
all traffic goes over HTTPS.

For development with hot reload (optional, outside of compose):
```bash
cd App/Frontend
npm install
npm run dev
# Available at http://localhost:3000 (direct access, without TLS)
```

---

## Technical Specification

### Automatic Classification
- **Model**: Google Gemini 3.6 Flash
- **Approach**: Hybrid (deterministic filtering + LLM)
- **Full documentation**: `docs/parameters_gemini.md` and `docs/anexo_h_prompt_gemini.md`
- **Exact prompt**: `docs/prompt_gemini.txt`
- **Parameters**: temperature=0.3, top_p=0.9, max_tokens=100, timeout=30s

### Reproducibility
The system can be replicated exactly by following:
1. Prompt: `docs/prompt_gemini.txt`
2. Parameters: `docs/parameters_gemini.md`
3. Workflow: `n8n/workflow.json`
4. Code: `App/Backend/`
5. Configuration: `docker-compose.yml`

**Note**: The validation corpus (200 labeled cases) is versioned **only in its pseudonymized version**: `data/corpus_evaluacion_pseudonimizado.json` and `data/Corpus Tesis - Hoja 1 (pseudonimizado).csv`. The pre-pseudonymization originals contain personal data (PII) and are NEVER versioned (Ley 25.326). With the pseudonymized corpus present, the `evaluation/` suite runs in a clean clone.

## Anti-secrets hook (required on clone)

The repo includes a pre-commit hook in `.githooks/pre-commit` that blocks commits with
API keys, private keys or `.env` files. Activate it once after cloning:

```bash
git config core.hooksPath .githooks
```

Real keys go **only** in `.env` (ignored by git); only `.env.example` templates
with placeholders enter the repo. On a false positive, add the `gitleaks:allow`
marker on that line. If you also have [gitleaks](https://github.com/gitleaks/gitleaks)
installed, the hook uses it as an extra scanning layer.

As a backup to the hook, the `secret-scan` CI job runs gitleaks over the full
git history (allowlist in `.gitleaks.toml`) and runs the Engram memory scanner
(`scripts/security/scan_engram_secrets.py`), which does decompress the `.gz`.

## Shared project memory (engram)

The `.engram/` directory versions the project's technical memory (decisions, resolved bugs, conventions) so that it travels with the code and can be recovered by any collaborator.

### Workflow

```bash
# Before pushing — export the new memory of THIS project:
engram sync
git add .engram && git commit -m "chore(engram): sync project memory"

# After cloning or pulling — import the memory into the local engram:
engram sync --import
```

**Never use `engram sync --all`**: it would export the memory of ALL the machine's projects into this repository. The command without flags filters automatically by this project.

Engram version in use, known incremental export defect (global watermark), CI integrity guard and append-only recovery procedure: see [`docs/engram-memory.md`](docs/engram-memory.md).
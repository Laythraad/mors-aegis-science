# MORS AEGIS Science

MORS AEGIS Science is a research application for exploring combustion and related scientific datasets. It combines source-linked records, investigation-specific analysis, and tools for inspecting experimental data without treating different studies as one interchangeable dataset.

## What is included

- **Combustion research:** investigation records and analysis modules for BASS, FLEX, cool flames, and related experiments.
- **Dataset inspection:** CSV validation, descriptive analysis, and provenance-aware handling of uploaded data.
- **Scientific references:** source records and context kept distinct from experimental measurements.
- **Quantum demonstrations:** local circuit and kernel experiments through Qiskit and Aer; these are simulations, not remote quantum-hardware runs.
- **API:** a FastAPI application with session-based access controls for protected operations.

The application is a research and learning tool. Its outputs are not certified fire-safety guidance, operational procedures, or a substitute for review by a qualified specialist.

## Requirements

- Python 3.12
- pip
- Linux, macOS, or Windows for local development
- Docker for the container workflow

## Run locally

Create and activate a virtual environment, then install the pinned dependencies:

```bash
python3.12 -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows PowerShell
# .venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt
```

Configure authentication before exposing the service. The application reads its access settings from environment variables:

- `AEGIS_ACCESS_TOKEN`: one access token for the local owner.
- `AEGIS_USERS_JSON`: optional JSON object mapping owner names to access tokens.

Tokens must be at least 12 characters and must not use the `REPLACE_` placeholder prefix. Use long, randomly generated values in real deployments. Do not commit secrets or place them in source files.

Start the API:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

The API listens on `http://127.0.0.1:8000`. Keep it bound to loopback for local use. If you deploy it, configure the platform's private environment variables and review the authentication, trusted-origin, upload, and storage settings first.

## Tests and lint

Install the development dependencies and run the test suite:

```bash
python -m pip install -r requirements-dev.txt
PYTHONPATH=. pytest -q
ruff check app tests
```

The repository includes a Docker test stage that runs the test suite. The runtime image starts Uvicorn on the platform-provided `PORT`, defaulting to `10000`.

## Container

Build the runtime image from the repository root:

```bash
docker build --target runtime -t mors-aegis-science .
docker run --rm -p 10000:10000 -e PORT=10000 mors-aegis-science
```

For a deployment, provide the required access token through the platform's secret/environment-variable settings. Do not bake credentials into the image.

## Project layout

- `app/` — API, authentication helpers, scientific analysis modules, and browser assets.
- `tests/` — automated tests.
- `exports/` — bundled scientific catalog and supporting exports.
- `requirements.txt` — pinned runtime dependencies.
- `requirements-dev.txt` — test and lint dependencies.
- `Dockerfile` — test and runtime image stages.

## Data and interpretation

Keep source observations, computed results, model estimates, AI-generated interpretations, and hypotheses clearly distinguished. Preserve the original source values and units; do not infer calibration or physical meaning when the source does not provide it. Record source links and limitations alongside any analysis that is shared.

## Security

- Keep credentials outside Git and container images.
- Do not expose the development server or unauthenticated administrative interfaces to the public internet.
- Use HTTPS at the deployment edge and configure exact trusted origins where required.
- Treat uploaded files as untrusted input and retain the application's request-size and validation limits.
- Review `app/security.py` and the deployment configuration before changing authentication behavior.


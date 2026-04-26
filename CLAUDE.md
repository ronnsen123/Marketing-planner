# Marketing-planner

This repository vendors the **`ad-campaign-agent`** project from
[lavinigam-gcp/build-with-adk](https://github.com/lavinigam-gcp/build-with-adk)
(commit `e3f55ff1c348a686cd665211dd43815ca5feffe0`, path `ad-campaign-agent/`).

It is a Google **ADK (Agent Development Kit)** Python multi-agent system
(Campaign / Media / Review / Analytics sub-agents under a root coordinator)
designed to run on **Vertex AI Agent Engine** (recommended for Gemini 3) or
**Cloud Run**. See `README.md` for the full feature tour and `DEPLOYMENT.md`
for the in-depth deploy walkthrough.

## Layout

- `app/` — agent code (`agent.py` defines `root_agent`); tools, models,
  storage, and the `GlobalAdkApp` Agent Engine wrapper
  (`app/agent_engine_app.py`).
- `app/requirements.txt` — Python deps (google-adk, google-cloud-aiplatform,
  google-genai, etc.).
- `scripts/` — `deploy.sh` (Cloud Run), `deploy_ae.sh` /
  `deploy_ae_inline.py` (Agent Engine), `setup_gcp.sh` (bucket + product
  images bootstrap).
- `Makefile` — `make install`, `make playground`, `make deploy`,
  `make deploy-ae-global`, `make deploy-ae-global-trace`, etc.
- `tests/` — unit, integration, and E2E suites.
- `assets/` — product images used by the campaign demos.
- `.env.example` — template for required environment variables.

## Deploy quickstart (Vertex AI Agent Engine, primary target)

This sandbox does **not** have GCP credentials. Run these on a workstation
with `gcloud` installed and the target GCP project's billing enabled.

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project YOUR_PROJECT

export GOOGLE_CLOUD_PROJECT=YOUR_PROJECT
export GOOGLE_CLOUD_LOCATION=global
export GOOGLE_GENAI_USE_VERTEXAI=TRUE
export GCS_BUCKET=YOUR_BUCKET

make install
./scripts/setup_gcp.sh           # creates bucket, uploads product images
make deploy-ae-global-trace      # deploy with Cloud Trace enabled
```

Required IAM grant for the Agent Engine service account
(per upstream `DEPLOYMENT.md`):

```bash
PROJECT_NUMBER=$(gcloud projects describe "$GOOGLE_CLOUD_PROJECT" --format='value(projectNumber)')
gcloud projects add-iam-policy-binding "$GOOGLE_CLOUD_PROJECT" \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"
```

Cloud Run (alternative target): `make deploy` — see upstream `README.md` /
`DEPLOYMENT.md` for the dev-UI URL and API surface.

## Local execution

```bash
make install      # creates venv and installs app/requirements.txt
make playground   # launches `adk web --port 8501` against the local agent
```

## License & attribution

Apache License 2.0 — full text in `LICENSE`. Upstream attribution and the
pinned source commit are in `NOTICE`. The upstream repo's README declares
Apache-2.0 but ships without a `LICENSE` file; we include the standard
Apache-2.0 text here.

No code modifications were made during the import — this is a pure vendor
of `ad-campaign-agent/` at the commit listed above.

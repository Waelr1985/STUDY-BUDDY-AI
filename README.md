# Study Buddy AI

LLM-powered quiz generator and evaluator in a friendly Streamlit UI. Enter a topic, choose difficulty and type (MCQ or Fill‑in‑the‑Blank), and the app generates a quiz using structured prompts. Answer in the browser, get instant scoring, and export your results.

![Workflow](Workflow.jpg)

## Features

- LLM‑generated MCQs and Fill‑in‑the‑Blank questions
- Strict JSON schemas with Pydantic parsing and retries
- In‑app quiz taking, auto‑grading, and CSV export
- Configurable topic, difficulty, and number of questions
- Logging to file for easier debugging
- Containerized app; manifests for Kubernetes; Jenkins pipeline for CI/CD

## How It Works

1. You pick a question type (MCQ or Fill‑in‑the‑Blank), a topic, difficulty, and how many questions to generate.
2. The app prompts a Groq LLM using explicit JSON‑only templates to return structured questions.
3. Responses are parsed with `PydanticOutputParser` into data models; simple validations ensure schema quality.
4. Streamlit renders the quiz; you answer and submit.
5. The app evaluates your answers, shows a score, and can export results to CSV.

## Repository Structure

```
.
├─ application.py                 # Streamlit entrypoint and UI flow
├─ src/
│  ├─ generator/
│  │  └─ question_generator.py    # Orchestrates prompts → LLM → parsed questions (+validation)
│  ├─ prompts/
│  │  └─ templates.py             # MCQ and Fill‑in‑the‑Blank prompt templates
│  ├─ models/
│  │  └─ question_schemas.py      # Pydantic models for parsed LLM output
│  ├─ llm/
│  │  └─ groq_client.py           # `ChatGroq` client factory
│  ├─ utils/
│  │  └─ helpers.py               # `QuizManager`, rerun helper, CSV export
│  ├─ config/
│  │  └─ settings.py              # Env vars + defaults (model, temp, retries)
│  └─ common/
│     ├─ logger.py                # File logger to logs/log_YYYY‑MM‑DD.log
│     └─ custom_exception.py      # Error wrapper with file/line context
├─ manifests/
│  ├─ deployment.yaml             # K8s Deployment (Streamlit on :8501)
│  └─ service.yaml                # K8s Service (NodePort → 8501)
├─ Dockerfile                     # Container image (runs Streamlit)
├─ Jenkinsfile                    # CI/CD: build, push, update manifests, ArgoCD sync
├─ requirements.txt               # Python dependencies
├─ setup.py                       # Editable install configuration
├─ FULL_DOCUMENTATION.md          # Expanded environment/platform setup
└─ .gitignore                     # Ignores .env, venv, logs, etc.
```

## Configuration

- `GROQ_API_KEY` (required): Groq API key used by the LLM client.
- Defaults in `src/config/settings.py`:
  - `MODEL_NAME="llama-3.1-8b-instant"`
  - `TEMPERATURE=0.9` (raise/lower for creativity/consistency)
  - `MAX_RETRIES=3` (for parse/formatting robustness)

Create a `.env` in the project root:

```
GROQ_API_KEY=your_groq_api_key
```

## Local Setup

1) Install dependencies (editable mode):

```
pip install -e .
```

2) Run the app:

```
streamlit run application.py --server.port=8501
```

Then open http://localhost:8501

## Usage

- Choose question type (MCQ or Fill‑in‑the‑Blank), topic, difficulty, and count in the sidebar.
- Click “Generate Quiz” to fetch and display questions.
- Answer all questions and click “Submit Quiz” to get your score.
- Click “Save Results” to export a CSV; a download button will appear.

## Internals

- Prompting: `src/prompts/templates.py` constrains the LLM to return ONLY a JSON object with the expected fields.
- Parsing: `langchain.output_parsers.PydanticOutputParser` validates the shape. Retries help recover from minor LLM formatting issues.
- Validation: MCQ must include 4 options and a correct answer among them; Fill‑in must include an underscore blank (see note below).
- UI state: `QuizManager` tracks `questions`, `user_answers`, and `results` across Streamlit reruns.

## Docker

Build and run locally:

```
docker build -t study-buddy-ai:latest .
docker run --rm -p 8501:8501 -e GROQ_API_KEY=your_key study-buddy-ai:latest
```

## Kubernetes Manifests

- `manifests/deployment.yaml`:
  - 2 replicas, container exposes `8501`, image tag updated by CI.
  - Injects `GROQ_API_KEY` from the secret `groq-api-secret`.
- `manifests/service.yaml`:
  - Service `llmops-service` type `NodePort`, port 80 → targetPort 8501.

Create the secret in your cluster (example):

```
kubectl create secret generic groq-api-secret \
  --from-literal=GROQ_API_KEY="your_groq_api_key"
```

## CI/CD (Jenkins + DockerHub + ArgoCD)

The `Jenkinsfile` performs:
- Checkout from GitHub (`github-token`).
- Build Docker image `dataguru97/studybuddy:v${BUILD_NUMBER}`.
- Push to DockerHub using `dockerhub-token`.
- Update `manifests/deployment.yaml` image tag via `sed` and push the change to GitHub.
- Install `kubectl` and `argocd` CLI, then `argocd app sync study` (cluster access via `kubeconfig`).

You’ll need Jenkins credentials configured for GitHub, DockerHub, and cluster access, and an ArgoCD app (`study`) pointing at this repo path.

## Troubleshooting

- Parsing failures / “Invalid MCQ Structure”: lower temperature, increase retries, or regenerate. Ensure model availability and rate limits.
- Empty UI / no questions: verify `GROQ_API_KEY` is set and accessible to the container/pod.
- CSV not saving: ensure the process can write to the `results/` directory; check logs under `logs/`.
- K8s deploy not updating: confirm Jenkins updated the image tag in `manifests/deployment.yaml` and ArgoCD app synced successfully.

## Known Limitations

- Fill‑in prompt example uses `"_____"` while validation checks for `'___'`; both include underscores, but aligning the convention is recommended.
- Only two question types are implemented; no knowledge source grounding (pure LLM generation).
- No per‑user persistence beyond CSV exports; results aren’t stored in a database.

## Future Improvements

- Add more question types (true/false, short answer, coding)
- Improve formatting guardrails (JSON schema, function/tool calling)
- Add per‑topic banks and duplicate‑avoidance logic
- Persist scores/user sessions in a database; add analytics dashboard
- Add CI test jobs and a lightweight evaluation harness

---

For environment setup and platform guidance (Jenkins/ArgoCD), see `FULL_DOCUMENTATION.md`.


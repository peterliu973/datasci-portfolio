# MIDS Capstone 2026 — Court Logic: AI Supreme Court Debate Platform

> **Note:** This is a copy of the README from the private `court-logic` repository (commit `ad1cd38`, December 24, 2026), shared here because the code itself is private. Files it mentions that are not part of this copy are shown as plain text.

## Project Overview

An AI-powered platform for debates between AI speakers, on court cases or investment decisions. Speakers
are backed by passages from real documents, with links to them.

Every debate is one of three formats, applied to a subject:

| Format | Speakers are based on | Search | Court | Invest |
|---|---|---|---|---|
| **Persona** | A prompt; passages can be by anyone | BM25 | Court Personas | Invest Personas |
| **Individual** | Each person's own writings | FAISS | Court Panel | Invest Panel |
| **Coalition** | A group's combined writings | FAISS | Court Coalitions | Invest Coalitions |

A site is for one subject, chosen when it is deployed: see [Court or invest](#court-or-invest).

Each site also has a persona debate between two real people you pick, who only get their own writings:
**Court** (justices) and **Invest** (investors). They argue fixed sides, so not their real views.

**Key Capabilities:**

- **Debate** — Two sides argue over several rounds and a judge decides.
- **Simulate** — Nine AI justices, six AI investors or two coalitions discuss a question and vote. The server counts the votes.
- **Predict** — Forecast vote splits and opinion outcomes against gold-answer datasets (`backend/eval/`).
- **Podcast** — Generate AI-powered podcast-style audio from simulation transcripts using ElevenLabs or Amazon Polly TTS.
- **Visualize** — Interactive web UI for running debates, viewing results, and exploring justice positions.

---

## Quick Start

### 1. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment

Debates run on OpenRouter's free models. Create a key at https://openrouter.ai/keys and add it to a
`.env` file in the repository root:

```bash
OPENROUTER_API_KEY=your-key
```

### Court or invest

`APP_SUBJECT` decides what the whole site is about: its titles, debates, topics and help.

| `APP_SUBJECT` | Title | Debates |
|---|---|---|
| `court` (default) | Court Logic | Court, Court Personas, Court Panel, Court Coalitions |
| `invest` | Invest Logic | Invest, Invest Personas, Invest Panel, Invest Coalitions |

Set it in `.env` or the server's environment variables. For Docker, set it when building, because the image only
holds that subject's documents: `docker build --build-arg APP_SUBJECT=invest .`

### Settings

Without a key, Court Personas returns mock data and the other debates are unavailable.

| Variable | Meaning |
|---|---|
| `MODEL_PROVIDER` | `openrouter` (default) or `bedrock`. The app never switches to another provider by itself. |
| `MODEL_NAME` | The provider's model. Default: `openrouter/free`. `OPENROUTER_MODEL` also works. On OpenRouter, only that default and IDs ending in `:free` are free. |
| `AWS_REGION` | For `bedrock`, with your usual AWS credentials. Bedrock is not free. |
| `SKIP_BACKEND` | `true` by default. `false` uses the hosted Bedrock Agents for Court Personas, and a SageMaker endpoint for Court Coalitions if one is set; see `backend/README.md`. |
| `WEB_SEARCH` | `true` by default. Every debate looks up background on its topic once, except with the hosted Bedrock Agents; `false` turns that off. |
| `TAVILY_API_KEY` | Adds news to that lookup, through [Tavily](https://app.tavily.com) (1,000 free searches a month, one per debate). Without it, only Wikipedia is searched. |
| `WIKIPEDIA_CONTACT` | Optional email or web address, sent to Wikimedia with each lookup. It allows more requests per minute. |

Only keywords from the topic go to Wikipedia and Tavily. If a lookup fails, the debate runs without it.

**Add a provider:** write a `ChatModel` in `src/models/` and add it to `PROVIDERS` in
`src/models/__init__.py`. One with an OpenAI-style API only needs a few settings on
`OpenAICompatibleModel`; `openrouter.py` is an example.

### Formats and subjects

- `src/debates/formats/` holds the steps, voting and quote checks: `persona.py`, `individual.py` and
  `coalition.py` (a LangGraph graph), with `voting.py` shared by the last two.
- `src/debates/subjects/` holds the people, prompts, documents and wording: `court.py` and `invest.py`.

The coalition debates run as this graph. Dashed arrows depend on who has spoken and which round it is:

<img src="docs/langgraph.svg" alt="LangGraph steps of a coalition debate: open, speak (each coalition), next_round (while rounds are left), chair_vote, count_votes, close" width="620">

**Add a subject:** write a module like `invest.py`, with a function for each format it offers and a
`LOADERS` list of them. Give it a `SUBJECT` (the site's name) and
a `SUBTITLE`, add it to `SUBJECTS` in `src/debates/__init__.py`, and add a way to read its documents in
`build_index.py`. Keep its files in `data/<subject>/`, and list the search files in `.dockerignore`. The UI picks it
up without changes, but text without its own wording is about court cases.

### Search indexes

Both are built in advance and committed. Each subject has its own folder: `data/court/` and `data/invest/`.

| Files | Used for | Rebuild |
|---|---|---|
| `data/<subject>/*_index.sqlite` | BM25 (matches words), and the text of every passage | `python -m src.debates.build_index court` or `invest` |
| `data/<subject>/faiss/` | FAISS (matches meaning); numbers only, no text | `python -m src.debates.build_vectors [court] [invest]` |

Rebuild the FAISS files after every change to an index. If they don't match it, the debates that use FAISS fall back to BM25
and log a warning. The court files take about 15 minutes. FAISS uses the bge-small embedding model (65 MB), which runs on the
server for free and downloads to `data/models/` on first use.

The opinions come from `data/court/final_data_enriched.json` (2021-2024), with links from `data/court/opinion_links.json`
(official PDFs, or CourtListener where those are gone).

**Add an investor or their writings:**

1. Create `data/invest/investors/<id>/` with a `profile.json` holding `name`, `role` and
   `approach`.
2. List their web pages in `sources.json` (format in `src/debates/collect.py`) and
   download them. The downloader follows robots.txt and skips logins, paywalls and
   blocked sites. You can also add `.txt`, `.md` or `.pdf` files by hand, named like
   `2023 Shareholder Letter.pdf`.
3. Label them `Bull` or `Bear` in `OUTLOOKS` in `src/debates/subjects/invest.py`.
4. Rebuild the index and commit it. It contains the full text of the writings, which
   are copyrighted, so keep the repository private. Git ignores the downloaded files.

The page also links each argument to the web pages its passages came from. Models misquote,
so the server removes the quotation marks from any quote that is not in those passages.

Files starting with `Sample` are AI-written placeholders. They must not be quoted, and
are left out once the investor has real documents.

```bash
pip install -r requirements-index.txt
python -m src.debates.collect                  # or add an investor's id
python -m src.debates.build_index invest
python -m src.debates.build_vectors invest
```

### How a vote works

- **Court Panel:** the Chief Justice opens with a yes/no question and what each answer decides. The justices
  each give a statement and vote, and the most senior justice in the majority (the Chief Justice first) writes
  the opinion. You can leave out associates, but the Chief Justice always presides.
- **Invest Panel:** the same, without an opening. A neutral summary follows the vote.
- **Coalitions:** two groups argue over three rounds, steered by a chair (Roberts or Dalio). Each group
  casts one vote per member, and the chair votes last. The conservative justices have five of nine votes, so
  they always win when they disagree with the liberal ones.

The server checks and counts the votes. With a tie there is no decision.

OpenRouter's free tier allows 50 requests a day and 20 a minute, shared by everyone using the site:

| Debate | Requests, at least |
|---|---|
| Two-sided debates | 2 per round + 1 |
| Court Panel | 11, one less for each justice left out |
| Coalitions | 11 |
| Invest Panel | 7, one less for each investor left out |

### 3. Run locally

```bash
# Start the Flask server (serves UI + API)
./start.sh
# Visit http://localhost:8080
```

Or run the older LangGraph simulation (needs AWS) from the CLI:

```bash
python backend/run_local.py "A state passes a law banning all encryption..."
```

### 4. Run tests

```bash
python -m unittest discover tests   # no server or API key needed
python test_api.py
python test_bedrock_agents.py
```

---

## Architecture

The platform is composed of these layers:

| Layer | Component | Description |
|---|---|---|
| **Web UI** | `ui/` | Static HTML/CSS/JS frontend with debate interface |
| **Flask API** | `app.py` | Backend server — routes for debates, simulations, and podcast generation |
| **Debates** | `src/debates/` | Formats, subjects and search |
| **Models** | `src/models/` | AI model providers |
| **Older Korin engine** | `backend/` | LangGraph SCOTUS simulation for a SageMaker container, with an evaluation pipeline |
| **Bedrock Agents** | `src/agents/` | AWS Bedrock agent wrappers — Conservative & Liberal debate agents, debate flow, judge agent |

For detailed architecture diagrams see [backend/ARCHITECTURE.md](backend/ARCHITECTURE.md).

### API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `GET` | `/api/personas` | List debate personas |
| `GET` | `/api/debate-types` | List debate types, their personas and UI wording |
| `POST` | `/api/debate/start` | Start a two-sided debate |
| `POST` | `/api/debate/<id>/round` | Process a debate round |
| `POST` | `/api/debate/<id>/argue` | Submit an argument |
| `POST` | `/api/debate/run` | Run a full two-sided debate |
| `GET` | `/api/debate/<id>/verdict` | Get judge verdict |
| `POST` | `/api/korin/simulate` | Run a simulation (JSON): `case_description`, `model` (an ID from `/api/debate-types`), optional `participant_ids` |
| `POST` | `/api/korin/simulate/stream` | The same, as an SSE stream |
| `GET` | `/api/korin/justices` | List the nine justices of Court Panel |
| `POST` | `/api/korin/justice-verdict` | One justice's own view of a finished simulation |
| `POST` | `/api/podcast/generate` | Generate podcast audio (MP3) or script |
| `POST` | `/api/podcast/script` | Generate podcast script only |

---

## Repository Structure

```text
mids-capstone-2026/
├── app.py                  # Flask server — serves UI + all API endpoints
├── requirements.txt        # Top-level Python dependencies
├── Dockerfile              # Docker image for AWS App Runner
├── apprunner.yaml          # AWS App Runner service config
├── start.sh                # Local dev startup script
├── test_api.py             # API integration tests
├── test_bedrock_agents.py  # Bedrock agent tests
│
├── ui/                     # Static web frontend
│   ├── index.html          # Main page (password-gated)
│   ├── css/styles.css      # Styles
│   └── js/                 # Client-side logic (state, UI, data, main)
│
├── backend/                # Older Korin engine (SageMaker container)
│   ├── README.md           # Full backend documentation
│   ├── ARCHITECTURE.md     # Mermaid architecture diagrams
│   ├── Dockerfile          # SageMaker-compatible container
│   ├── serve.py            # FastAPI server (SageMaker endpoints)
│   ├── run_local.py        # Local CLI runner
│   ├── src/                # Core modules
│   │   ├── config.py       # Centralized configuration (AWS, LLM, simulation)
│   │   ├── llm.py          # LLM factory (SageMaker / HuggingFace / Bedrock)
│   │   ├── graph.py        # Primary LangGraph workflow (coalition + individual justice)
│   │   ├── justices.py     # 9 justice profiles with personas & ideologies
│   │   ├── prompts.py      # Prompt templates
│   │   ├── tools.py        # Research tools (Wikipedia, Google News)
│   │   ├── vectorstore.py  # S3 → FAISS vector store management
│   │   └── podcast.py      # Podcast generation (LLM script + TTS)
│   ├── eval/               # Evaluation pipeline (metrics, LLM-judge, RAGAS)
│   └── scripts/            # Build, deploy, and seed scripts
│
├── src/
│   ├── models/             # AI model providers: OpenRouter, Bedrock
│   ├── debates/            # Debate formats, subjects and search
│   ├── agents/
│   │   ├── bedrock_agents.py  # Conservative & Liberal Bedrock debate agents
│   │   └── bedrock_flow.py    # Bedrock debate flow + judge agent
│   ├── app/
│   │   └── streamlit_app.py   # Streamlit chat UI (experimental)
│   ├── features/           # Feature engineering modules
│   └── processing/         # Data cleaning & ingestion pipelines
│
├── data/
│   ├── court/              # Opinions, case summaries and search files
│   └── invest/             # Investors' writings and search files
├── notebooks/              # Jupyter notebooks (preprocessing, EDA, enrichment)
└── test-app/               # Streamlit test app (experimental)
```

---

## Deployment

### Render

Add `OPENROUTER_API_KEY` and `APP_SUBJECT` to the service's environment variables. For one site of each kind, create
two services from this repository. With the `Dockerfile` that is all: Render also uses the variables while building,
so redeploy after changing `APP_SUBJECT`.

Without Docker, use one worker, because each worker loads its own copy of the embedding model:

```bash
# Build command
pip install -r requirements.txt && python -m src.debates.build_vectors --download-model
# Start command
gunicorn --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 60 app:app
```

The app takes about 45 MB, and about 300 MB once a panel or coalition debate has loaded FAISS and the embedding
model (measured on Windows).

### AWS App Runner (Docker)

```bash
# Build and run locally
docker build -t court-logic .   # add --build-arg APP_SUBJECT=invest for that site
docker run -p 8080:8080 --env-file .env court-logic

# Deploy to App Runner using apprunner.yaml
```

### SageMaker (Korin backend)

See `backend/README.md` for building the Docker image,
pushing to ECR, and deploying to a SageMaker real-time endpoint.

---

## Documentation

| Document | Description |
|---|---|
| `backend/README.md` | Full Korin backend docs — LLM providers, simulation params, API, evaluation |
| [backend/ARCHITECTURE.md](backend/ARCHITECTURE.md) | System architecture diagrams (Mermaid) |
| `backend/eval/README.md` | Evaluation pipeline — metrics, gold-answer format, CLI |

---

## License

MIT
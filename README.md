# Screenwriter Studio

![Python tests](https://github.com/raverer/Screenwriter-Studio/actions/workflows/ci.yml/badge.svg?branch=main)

**A local-first, AI-assisted screenwriting workspace built with Python, Streamlit, SQLite, and Ollama.**

Screenwriter Studio is a creative writing application designed to help writers develop stories, explore narrative structures, plan scenes, maintain story continuity, organise research, and generate screenplay drafts using locally running language models.

The application combines narrative planning tools with AI-assisted writing while keeping the writer in control of reviewing, editing, and approving creative decisions.

---

## Screenshots

### Main Workspace

![Screenwriter Studio main workspace](assets/screenshots/01-main-workspace.png)

### Story Architecture

![Story Architecture](assets/screenshots/02-story-architecture.png)

Explore narrative frameworks and receive explainable, heuristic-based recommendations according to the storytelling engine and intended audience experience.

### Research Library (RAG)

![Research Library](assets/screenshots/03-research-library.png)

Upload research documents, index them locally, and retrieve relevant excerpts through semantic search.

### Screenplay Generation

![Screenplay output](assets/screenshots/04-screenplay-output.png)

Generate screenplay scenes from structured scene plans, with the ability to review and approve the blueprint before generation.

---

## Core Features

### Story Architecture

- Explore seven narrative frameworks.
- Evaluate structures against genre, audience experience, and storytelling engine.
- View ranked recommendations with explanations, strengths, cautions, and heuristic scoring.
- Generate a story-wide structural blueprint.
- Review, edit, validate, and approve the blueprint.
- Save approved story architecture with the project.

### Scene Blueprint

A structured scene-development workflow:

**Plan → Review/Edit → Approve → Generate**

Scene plans can include:

- Scene purpose
- Focus character
- Character want
- Scene objective
- Obstacle and conflict
- Character dynamics
- Setup
- Causal beats
- Escalation
- Turning point
- Ending or hook
- Continuity facts
- Unresolved questions

The approved blueprint is used as context during screenplay generation.

### Story Bible

Maintain persistent project-specific story information:

- Characters
- Locations
- Props
- Timeline events

Story Bible entries are saved locally and incorporated into scene-planning and screenplay-generation context to help maintain continuity.

### Research Library (RAG)

- Upload PDF, DOCX, TXT, and Markdown documents.
- Extract and chunk source text.
- Generate embeddings using Ollama.
- Store research material locally in SQLite.
- Search documents using semantic similarity.
- Retrieve relevant excerpts with source labels and PDF page references where available.
- Optionally incorporate retrieved research into writing prompts.

Research material remains separate from Story Bible facts and established story canon.

### Screenplay Generation

Generate screenplay scenes using a locally running Ollama language model.

The writing workflow combines project information, approved story architecture, Story Bible facts, scene plans, and optionally retrieved research.

### Script Doctor

Generate screenplay revision drafts while retaining the previous version for comparison.

### Continuity Checking

Run deterministic checks against established Story Bible information, including explicit numeric character-age references.

### Screenplay Validation

Check for common formatting issues, including:

- Missing scene headings
- Likely INT./EXT. mismatches
- Repeated transitions
- Camera-direction patterns

### Commercial and Micro Drama Workflows

Supported short-form formats:

| Format | Runtime |
|---|---|
| Advertisement | 15–120 seconds |
| TVC | 15–120 seconds |
| Micro Drama | 150–200 seconds |

These formats use complete timed blueprints, which can be reviewed and approved before generating the full script.

### Export

Export screenplay drafts as:

- DOCX
- PDF

### Local Project Persistence

Projects, writing workspaces, Story Bible records, research documents, approved Story Architectures, and related project information are saved locally in SQLite.

---

## Supported Formats

| Format | Workflow |
|---|---|
| Feature Film | Scene-by-scene planning and generation |
| OTT / Web Series | Scene-by-scene planning and generation |
| Short Film | Scene-by-scene planning and generation |
| Advertisement | Timed commercial blueprint and complete script |
| TVC | Timed television-commercial blueprint and complete script |
| Micro Drama | Timed dramatic blueprint and complete script |

Advertisement, TVC, and Micro Drama runtimes are selected in whole seconds and included in project metadata and generation prompts.

Commercial writing guidance focuses on audience hooks, propositions, benefits, brand moments, and calls to action where appropriate. The model is instructed not to invent product claims, prices, offers, endorsements, or legal copy.

Micro Drama guidance focuses on an immediate hook, central conflict, escalation, and payoff, reversal, or cliffhanger.

---

## Workflow

The typical feature-film workflow is:

1. Create or load a project.
2. Define project settings, genre, premise, characters, tone, and other context.
3. Explore narrative frameworks through Story Architecture.
4. Generate and approve a story-wide architecture.
5. Maintain the Story Bible.
6. Add research documents to the Research Library when required.
7. Plan individual scenes using Scene Blueprint.
8. Review and edit the proposed scene plan.
9. Approve the plan.
10. Generate the screenplay scene.
11. Review continuity and screenplay validation results.
12. Revise using Script Doctor or manual editing.
13. Export the screenplay.

The commercial and Micro Drama workflows use a complete timed blueprint before full-script generation.

---

## Architecture

| Module | Responsibility |
|---|---|
| `app.py` | Streamlit application, project setup, generation workflow, and exports |
| `story_bible.py` | SQLite persistence for projects, workspaces, and Story Bible |
| `story_bible_ui.py` | Story Bible management interface |
| `story_bible_extractor.py` | Story Bible extraction prompts, validation, and approval logic |
| `story_bible_extraction_ui.py` | Review and approval workflow for extracted records |
| `continuity_checker.py` | Deterministic character-age continuity checks |
| `screenplay_validator.py` | Screenplay formatting validation |
| `story_structure.py` | Definitions of seven narrative frameworks |
| `structure_recommender.py` | Explainable structure recommendations |
| `story_architecture.py` | Architecture generation and validation |
| `screenplay_formats.py` | Format definitions and runtime validation |
| `story_architecture_ui.py` | Story Architecture interface |
| `research_rag.py` | Document extraction, chunking, embeddings, storage, and retrieval |
| `research_rag_ui.py` | Research Library upload and search interface |
| `tests/` | Unit tests for application logic and validation |

Additional technical documentation:

- [Architecture](docs/ARCHITECTURE.md)
- [Story Structure Engine](docs/STORY_STRUCTURE_ENGINE.md)

---

## Technology Stack

- **Python** — application logic
- **Streamlit** — interactive web interface
- **Ollama** — locally running language models and embedding generation
- **SQLite** — local project and research storage
- **Requests** — communication with Ollama
- **python-docx** — DOCX export and document processing
- **ReportLab** — PDF generation
- **NumPy / Python utilities** — retrieval and supporting
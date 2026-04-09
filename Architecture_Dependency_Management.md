# B2C SaaS Dependency Management & Architecture (v11)

## Architecture Overview
The Investment Advisor platform has migrated away from monolithic `docker-compose.yml` to cloud-native Kubernetes manifests tailored for **Google Cloud Platform (GCP)**.

- **Frontend Tier**: Next.js deployed via Node container, routing managed via standard GCE Ingress.
- **Backend Tier**: Python 3.10-slim MCP Server & Streamlit Dashboard.
- **Stateful DB Tier**: Postgres & Redis isolated into Kubernetes `StatefulSets` backed by `pd-ssd`/`pd-standard` StorageClasses.

## Dependency Resolution (`uv` Migration)
As part of Phase 11 (B2C Infrastructure Evolutions):
1. Legacy `requirements.txt` is **permanently deleted**.
2. All packages are precisely tracked and locked in `pyproject.toml` and `uv.lock`.
3. High-performance, multi-stage Dockerfiles use Astral's `ghcr.io/astral-sh/uv:latest` to resolve and compile virtual environments natively, delivering 10x-100x faster CI build speeds over legacy pip.

### Operational Commands
To synchronize project dependencies locally:
```bash
uv sync
```
To add a new dependency:
```bash
uv add pydantic>=2.0.0
```
To run tests utilizing the locked virtual environment:
```bash
uv run pytest tests/unit
```

## Modular Skill Architecture (Agent Plugins)
Phase 11 introduces a decentralized, skill-based architecture to replace monolithic agent classes. Instead of hardcoding specialized logic into large agent files (e.g., `ActionExtractorAgent`), features are now implemented as standalone **Skills** under `src/agents/skills/`.

### Core Components
1. **Skill Registry**: Automatically discovers plugins in the `src/agents/skills/` directory via `metadata.json`.
2. **Skill Loader**: Provides a unified asynchronous interface for any agent or service to invoke a skill (e.g., `await loader.run_skill("extract_actions", ...)`).
3. **Decoupled Logic**: Business logic is isolated from the `AgentFactory`, reducing technical debt and circular dependencies.

### Example: Action Extractor
The extraction of trade orders from council decisions has been migrated from a dedicated agent to the `extract_actions` skill.
- **Location**: `src/agents/skills/extract_actions/`
- **Invocation**:
  ```python
  from src.agents.skills.skill_loader import SkillLoader
  loader = SkillLoader(user_id=user_id)
  trades_json = await loader.run_skill("extract_actions", user_id=user_id, decision_text=text)
  ```

All CI Pipelines strictly mirror the `uv` build directives enforced inside `/services/*/Dockerfile`.

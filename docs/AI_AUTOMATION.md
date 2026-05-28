# AI Automation

The platform separates deterministic governance logic from optional external AI analysis. This keeps the demo explainable, repeatable, and safe to run without internet access or paid model keys.

## Runtime AI components

### Local deterministic reasoning

`backend/app/core/secure_ai_inference.py` contains the local reasoning engine. It performs:

- risk band classification,
- rule score calculation,
- case trust score calculation,
- templated explanations.

This engine does not call the internet and is always available.

### Multi-agent analysis

`backend/app/core/agent_orchestrator.py` creates several agent perspectives for a case:

- `graph_analyst`: explains suspicious graph pathways,
- `policy_critic`: identifies governance and policy violations,
- `counterfactual_agent`: checks benign explanations and unresolved risk,
- `remediation_agent`: recommends audit remediation steps.

Each agent first produces a local deterministic opinion. If external AI is enabled and an approved model is configured, the agent may add a supplemental external opinion.

### Model governance

`backend/app/core/model_governor.py` controls external AI usage:

- external AI is enabled only when `ENABLE_EXTERNAL_AI` and an API key allow it,
- only models listed in `EXTERNAL_AI_MODELS` are permitted,
- entity IDs, case IDs, and high-value numbers are redacted before external egress,
- local deterministic reasoning remains the system of record.

### Policy and regulatory intelligence

`backend/app/core/compliance_engine.py` extracts text from uploaded `.txt`, `.md`, `.json`, `.csv`, `.docx`, and `.pdf` files. It turns obligation-like text into policy rules and can optionally ask an approved external model to summarize government-policy obligations.

## How it was built and used

AI assistance was used during development to:

- structure the hackathon system architecture,
- connect FastAPI routes to the dashboard experience,
- draft and refine documentation,
- prepare the public repository for review,
- identify which generated files and runtime artifacts should stay out of Git.

The shipped code keeps the critical audit logic explicit in source files and tests. AI output is not a hidden dependency: reviewers can inspect the rule engine, graph reasoning, model governor, audit chain, and API endpoints directly.

## Configuration

Air-gapped local mode:

```env
ENABLE_EXTERNAL_AI=false
OPENAI_API_KEY=
EXTERNAL_AI_API_KEY=
```

Hybrid mode with supplemental external analysis:

```env
ENABLE_EXTERNAL_AI=auto
OPENAI_API_KEY=your_key_here
EXTERNAL_AI_MODELS=gpt-4o-mini,gpt-4.1-mini
```

Use production-grade secrets and stricter egress governance before any real deployment.

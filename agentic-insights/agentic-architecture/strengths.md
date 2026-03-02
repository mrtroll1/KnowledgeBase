# Agentic Architecture — Strengths

**Source:** Republic/Agent
**Tags:** architecture, agentic-workflows, knowledge-management, RAG

Strong intuition for the right architectural direction: recognizing that scattered knowledge across static files, templates, and DB is messy, and that teaching an agent should happen through conversation rather than code deployments. Correctly identified the tension between prompt templates (structural, belong in code) and knowledge (semantic, should be dynamic). The codebase follows clean patterns — deterministic prompt composition, proper separation between gateway/domain/bot layers, and consistent conventions throughout.

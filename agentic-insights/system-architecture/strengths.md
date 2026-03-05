# System Architecture — Strengths

**Source:** Republic Agent
**Tags:** rag, architecture, ai-agents, text-to-sql

Correctly identifies when semantic search (RAG) is fundamentally the wrong tool — recognizes that temporal/structured queries like "today's articles" need structured data access, not embedding similarity. Proposes pragmatic hybrid solutions (text-to-SQL + RAG) rather than over-engineering either approach. Good instinct to avoid hardcoded decision trees in favor of flexible LLM-driven routing.

# Agentic Architecture — Weaknesses

**Source:** Republic/Agent
**Tags:** architecture, agentic-workflows, knowledge-management, RAG, memory, agentic-ai, telegram-bot

Tends to build logging/tracking infrastructure (llm_classifications, code_tasks with ratings) without ever reading the data back or using it to improve the system. This is a common pattern where observability is built but the feedback loop is never closed. The challenge now is designing the retrieval and learning architecture that actually closes those loops.

The current system has no explicit environment/context awareness — the same conversation template and knowledge loading path is used regardless of whether the bot is in admin DM, editorial group, or contractor DM. The /teach command stores entries without deduplication or contradiction detection, which will accumulate noise over time. Conversation history is loaded fully verbatim with no compression strategy, which will become a token budget problem as conversations grow longer.

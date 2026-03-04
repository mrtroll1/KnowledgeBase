# Agentic Architecture — Weaknesses

**Source:** Republic/Agent
**Tags:** architecture, agentic-workflows, knowledge-management, RAG, memory, memory-systems, agentic-ai, telegram-bot, security

Tends to build logging/tracking infrastructure (llm_classifications, code_tasks with ratings) without ever reading the data back or using it to improve the system. This is a common pattern where observability is built but the feedback loop is never closed. The challenge now is designing the retrieval and learning architecture that actually closes those loops.

The current system has no explicit environment/context awareness — the same conversation template and knowledge loading path is used regardless of whether the bot is in admin DM, editorial group, or contractor DM. The LLM has no awareness of which environment it is operating in — routing is handled in code but the prompt template is environment-agnostic. Knowledge retrieval lacks domain filtering based on environment context, so the LLM receives the same knowledge regardless of whether it's in an admin DM or editorial group.

Security gap: implicit teaching detection via `_TEACHING_KEYWORDS` runs for any user (not just admin), allowing potential memory poisoning in group chats. No deduplication or contradiction detection when storing teachings (both via `/teach` and implicit detection), which will cause memory sprawl over time. Conversation history is loaded fully verbatim with no compression strategy, which will become a token budget problem as conversations grow longer.

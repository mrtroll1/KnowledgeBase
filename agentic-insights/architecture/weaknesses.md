# Architecture — Weaknesses

**Source:** Republic/Agent
**Tags:** telegram-bot, python, design-patterns, architecture, security

Tendency to add features prematurely before the core loop is proven. The /signed and /upload commands were essentially stubs — /signed just printed a message with no actual state tracking, and /upload required a reply-to-PDF workflow that was awkward in Telegram. The mock PDF mode was a testing crutch (hand-crafted PDF bytes!) that should have been a proper test fixture or just skipped entirely. Pattern: build the happy path end-to-end first, then add admin tooling once the flow is actually being used.

Also, the backend/__init__.py facade has a code smell — `generate_invoice()` was doing lazy imports and checking `USE_MOCK_PDF` inline, mixing configuration with wiring. The facade should be a thin pass-through, not a place for conditional logic.

The `.env` file is committed to git with real credentials (API keys, tokens, passwords in `setup-server.sh`). The `.gitignore` has `config/*` but the `.env` is still tracked. All state is in Google Sheets with no local caching, which means every operation requires network calls. No database for persistent state tracking (email thread tracking, conversation history). The `EMAIL_ADDRESS` env var currently serves double duty (both support inbox and personal inbox `i.dobrovolsky@`), which will need to be separated.

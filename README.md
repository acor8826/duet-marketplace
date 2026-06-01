# duet-marketplace

Claude plugin marketplace for **duet** — two-model consensus collaboration between Claude Opus 4.8 and OpenAI GPT-5.5 via the duet-bridge MCP connector.

Add in claude.ai or Claude Code:
- claude.ai: Customize -> Plugins -> Add marketplace -> `acor8826/duet-marketplace`, then install **duet**.
- Claude Code: `/plugin marketplace add acor8826/duet-marketplace` then `/plugin install duet@duet-marketplace`.

Provides the `/duet` slash command plus an auto-triggering skill. Requires the **duet-bridge** connector (URL only; no credentials are included in this repo).

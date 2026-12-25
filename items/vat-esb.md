---
id: vat-esb
---

Today a re-run stops with "backlog/ already exists but its vat.toml is missing or invalid; fix it by hand".
Follow-up to the agent-instructions change to `vat init` (CMD-INIT-008).
To decide: infer the prefix from existing IDs in backlog.md / .used-ids, or prompt for it; how to keep other settings when the file is only partly invalid; what to do in non-interactive shells.

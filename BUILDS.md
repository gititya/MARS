---
status: "shipped"
current_state: "MARS defaults to GPT-6.3 Astra and Claude Fable 5.2, with GPT-6.2 Sol in Balanced mode. Astra and Sol respond through OpenAI, and Fable responds through the MARS OpenRouter key."
next_action: "Refresh the saved Anthropic credential before running a debate with the direct Fable connection."
things_to_know:
  - "Security update 2026-10-26: PR #14 merged; aiohttp 3.14.4 and yarl 1.25.1 installed in the existing canonical environment. All eight aiohttp alerts cleared. The fresh GitHub check reports six other alerts: pypdf #32–34 (high; fixed in 6.21.2), filelock #35 (high) and #36–37 (low; fixed in 4.2.1). Those updates and other pre-existing environment/lockfile differences are outside this approved patch."
  - "The product pivot is refinement, not pass/fail review."
  - "Debate health (accept/revise/defend mix, reopened concerns) is measured automatically via `mars session analyze`, surfaced after every `mars run`."
  - "Model IDs are single-sourced in mars/registry.py (FRONTIER_MODELS + BALANCED_MODELS); config.example.yaml regenerates via `python -m mars.registry`."
  - "The two debaters must be DIFFERENT model families (checked by mars/config.model_family), so OpenRouter can't sneak two same-family models past the guard."
  - "Docker, web app, and Gemini end-to-end were descoped 2026-07-12."
what_it_is: "CLI experiment that refines rough ideas through a multi-agent debate loop."
read_next:
  - "README.md"
  - "SKILL.md"
  - "mars/"
  - "prompts/"
agent_notes:
  - "Product direction is refinement, not pass/fail review."
  - "Do not assume the CLI should become a web app — that was descoped."
  - "Match debaters by tier (Astra 6.3↔Fable 5.2 or Sol 6.2↔Opus 5.5); crossing tiers collapses the debate."
safe_first_action: "Read README.md and SKILL.md, then inspect the current CLI flow before changing product surface."
updated_at: "2026-12-14"
updated_by: "codex"
---

## Build inbox
Free-write feature ideas, follow-ups, and "do this next" notes here. Keep coding-agent implementation detail in `SKILL.md`.

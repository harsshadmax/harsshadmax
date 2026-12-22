# AGENTS.md

Use these defaults when working on Harsshad PA’s projects. Read the repository README, local contributor instructions, and relevant project config before editing. Follow the project’s own commands and conventions for the area you touch.

## Code and architecture

- Keep calculations, scoring, permissions, and state transitions in deterministic, testable code. Put domain rules in focused functions and keep them separate from UI, prompts, and I/O where the project has those boundaries.
- Validate external input at the point of entry. Preserve API contracts, existing data behavior, approval checks, and audit records when changing a workflow.
- Reuse existing modules, components, and design tokens. Follow the project’s stack, package manager, lockfile, and formatting. Keep changes focused on the request.
- Pair status colors with text, icons, or numbers so the meaning remains clear without color.

## AI, automation, and data

- Use models to extract, summarize, or explain evidence. Compute figures and enforce permissions in code. Verify extracted fields before they affect decisions. Preserve a template fallback wherever the project supports running without an API key.
- Preserve local processing in local-first projects. For RAG changes, verify both a grounded answer and what happens when the source lacks the answer.
- Use synthetic or sanitized fixtures for demos and tests. Keep secrets in the project’s existing credential store or environment and out of source, logs, examples, and workflow exports.
- Show the input, rule, source, or factor behind important results. Label simulations, synthetic data, draft outputs, and known data gaps.

## Verification and handoff

- Run the checks defined by the repository for the area you changed. Start with focused tests for rules or regressions, then run the relevant lint, type, build, or integration checks. Verify the normal user path when behavior changes.
- For Docker or n8n changes, check the affected workflow end to end with a safe fixture when the local stack is available. Document first-time setup separately from recurring commands.
- Update docs when setup, behavior, or assumptions change. Give copyable commands, identify the directory or shell when it matters, and show the expected result. Use Mermaid when a diagram clarifies a workflow or service boundary.
- In the handoff, summarize the change, report the checks you ran and their results, and identify anything still unverified. If asked to commit, use a short subject that names the affected area or behavior.

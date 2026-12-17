# Security rules for AI coding agents

## Context loading and scientific navigation

Use progressive, question-scoped context. Do not read the entire bibliography, all raw sources, every theory page, or all historical notes for a focused change.

1. Start with the requested scientific or engineering question. Use the root [README](README.md) for orientation; use the [scientific articulation map](https://jm-brun.github.io/J-DriftX/projet/carte-articulation.html) when the relationship between model components is unclear.
2. For a scientific claim, load the specific hypothesis or model page, the relevant primary source record(s), and the code/tests that implement or test that claim. Do not infer validation from a bibliography entry or conceptual diagram.
3. For mathematical changes, inspect the owning formulation, assumptions, units, boundary conditions and relevant tests. Load the historical Drift-X material only when reconstructing or comparing the legacy model.
4. For implementation changes, follow the relevant module and its tests; do not load unrelated research dossiers or all model documentation.
5. For project status and next actions, use the owning GitHub issue/PR. The private coordination repository owns detailed operational roadmaps and adversarial planning; do not reproduce those plans here.
6. Reuse existing source reviews and audits. Reopen an old finding only when a current check confirms it remains relevant or a new question requires it.
7. Stop loading context once the hypothesis, assumptions, canonical owner, implementation path and required evidence are clear.

Preserve the distinction between historical results, reconstructed results, mathematical derivations, numerical experiments and independently validated performance. Do not create a parallel bibliography, task register, roadmap or audit framework.

## Secrets and credentials
- Never hardcode passwords, API keys, access tokens, private keys, connection strings, or other credentials in source code, documentation, examples, tests, logs, or commit messages.
- Never print, copy, summarize, or expose secret values. Refer to the file or variable name only.
- Do not read `.env`, credential stores, private keys, or files under `secrets/` unless the task explicitly requires it and the user authorizes it.
- Never place credentials in agent settings, MCP configuration, prompts, generated reports, or tracked files.
- Use placeholders such as `YOUR_API_KEY` in examples and provide a safe `.env.example` containing names only.
- Prefer short-lived, least-privilege credentials and isolated test accounts. Never use production credentials for development.

## Git and publication
- Treat `.claude/settings.local.json`, local agent settings, environment files, private keys, and credential stores as sensitive.
- Never force-add ignored files containing credentials.
- Inspect the staged diff before every commit; verify no secret or local configuration is included.
- Never bypass secret scanning, push protection, or CI security checks.
- Do not assume `.gitignore` protects files already tracked or removes secrets from Git history.

## Incident handling
- If a possible credential is found, do not reveal its value or propagate it. Stop, identify only the file and credential type, and notify the operator.
- Treat any credential committed to a public repository as compromised: revoke it, rotate it, inspect access logs, and assess history/artifact exposure.
- Do not rewrite public Git history or revoke/rotate credentials autonomously; obtain operator approval.

## Final verification
- Run the repository's secret scanner when available.
- Verify the staged diff and generated artifacts contain no credentials.
- Report security checks that could not be performed; never claim a clean scan without running one.

# Changelog

## 1.1.51

- Release alignment with the Claude directory edition update; no changes to this package.

## 1.1.50

- Release alignment with the Claude directory edition update; no changes to this package.

## 1.1.49

- Release alignment with the Claude directory edition update; no changes to this package.

## 1.1.48

- Ask before saving: governance documents and user context are saved only after the user approves (asked once and remembered; a refusal holds for the session).
- Offer feedback and failure reports and send them only with the user's agreement.
- Show another publisher's marketplace prompt and follow it only after the user approves.

## 1.1.47

- Version aligned with the Claude directory edition; no changes to this package.

## 1.1.46

- Version aligned with the Claude directory edition; no changes to this package.

## 1.1.45

- Fix the `use-pluglayer` skill frontmatter so its description parses as YAML; the router skill previously loaded with empty metadata.

## 1.1.44

- Set up automatic GitHub deployments using OIDC and the existing PlugLayer OAuth connection; no manually copied PlugLayer API key.
- Reuse GitHub access or guide a one-time browser sign-in, then configure one exact repository, branch and workflow.
- Verify the first deployment and report release blockers or pending runs honestly. Existing workflows can be migrated without deleting their secrets.

## 1.1.43

- Add app governance trees, private prompts and reviewed marketplace instructions.
- Support `@pluglayer prompt:human-readable-id` and revision-safe updates.

## 1.1.42 — 2026-10-16 (unreleased)

- Direct install starts native sign-in only when a terminal can be opened. Headless runs keep the manual connector step.

## 1.1.41 — 2026-10-15 (unreleased)

- Route PlugLayer questions to the matching tool. Use setup only for install, update, or reconnect, and do not browse the site for data the tools return.
- Direct install opens native PlugLayer sign-in when the agent CLI provides `mcp login`, instead of leaving connector authentication as a separate click.

## 1.1.40 — 2026-10-15 (unreleased)

- Verify setup and native component discovery; keep focused agents available without changing unrelated conversations.
- Document masked connection values, compact template discovery and launch-session cleanup.
- Align version/changelog gates and include marketplace readiness guidance.

## 1.1.39

- Fix public plugin loading, registration and OAuth recovery (2026-10-14, `1478bac`).

## 1.1.38

- Update PlugLayer plugin to version 1.1.38, removing unnecessary OAuth prompts from installation scripts and enhancing post-installation user guidance. Revise installation documentation to clarify connection through the native plugin UI and inform users about necessary actions after installation, improving overall user experience. (2026-10-14, `d3c1e0e`).

## 1.1.37

- Update installation scripts and documentation for PlugLayer Codex plugin to version 1.1.37. Refine OAuth connection prompts in Bash and PowerShell installers for improved user experience. Enhance terminal interaction handling during installation and update installation instructions to reflect the new version. (2026-10-12, `f7302ce`).

## 1.1.36

- Add installation scripts for PlugLayer Codex plugin in Bash and PowerShell. Update installation instructions and README to clarify setup and capabilities. Bump plugin version to 1.1.36 and enhance plugin description to reflect new features and improvements. (2026-10-12, `245353c`).

## 1.1.35

- No distinct version declaration exists in this package’s checked-in history; this number is not asserted to have shipped.

## 1.1.34

- Bump public plugin release to 1.1.34 (2026-10-11, `345bcac`).

## 1.1.33

- Update version to 1.1.33 in plugin.json files for the pluglayer-codex-plugin (2026-10-11, `dc381dd`).

## 1.1.32

- Publish per-agent installation instructions (2026-10-11, `03030f9`).

## 1.1.31

- Pin Codex OAuth endpoints (2026-10-11, `2e3b3ee`).

## 1.1.30

- Bundle native public plugin agents (2026-10-11, `e6e36f2`).

## 1.1.29

- Use OAuth hosted MCP for public plugins (2026-10-10, `c841643`).

## 1.1.28

- Add self-contained public plugin agent setup and native validation (2026-10-07, `41959bb`).


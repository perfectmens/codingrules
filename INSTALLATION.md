# Installing These Rules in a Project

This repository is a rule library. It does not require a specific framework, agent, model, or plugin.

## Recommended approach

Copy the root instruction and the rules directory into the project that will be built:

```text
your-project/
├── AGENTS.md
├── CLAUDE.md
├── rules/
│   └── *.md
└── .cursor/
    └── rules/
        └── codingrules.mdc
```

You can copy only the rule files that apply to a smaller project, but keep the root instruction's links accurate.

## Codex and agents supporting AGENTS.md

- Place AGENTS.md at the repository root.
- Keep rule documents under rules/.
- The agent should read AGENTS.md first and then the relevant category documents.
- For subprojects with different conventions, add a nearer AGENTS.md and make its scope explicit.

## Claude Code

- Place CLAUDE.md at the repository root.
- The supplied CLAUDE.md imports AGENTS.md.
- Keep category rules in rules/ and instruct the agent to load only relevant files.
- If your Claude Code version or setup does not resolve the import, copy the applicable AGENTS.md instructions into CLAUDE.md and keep one canonical source to avoid drift.

## Cursor

- Place .cursor/rules/codingrules.mdc in the project.
- The supplied rule is always applied and points the agent to the root AGENTS.md.
- Keep category rules in rules/; include additional Cursor-specific rules only when a language, framework, or directory requires them.

## Other coding agents

- Use AGENTS.md as the portable baseline where supported.
- Otherwise, copy the mandatory operating loop and category-loading instructions into the agent's project instruction mechanism.
- Do not assume that a plugin command, skill format, or configuration path for one agent works in another.

## Tailoring to a project

Before implementation, add project-specific documentation for:
- Framework and runtime versions.
- Package manager and required scripts.
- Folder/module architecture.
- Authentication and authorization model.
- Database and migration workflow.
- API conventions and schema location.
- Testing strategy.
- Deployment environments and approval gates.
- Design tokens and component library.

Project-specific rules may add constraints but must not weaken security, privacy, accessibility, or human approval requirements in the shared baseline without an explicit, reviewed decision.

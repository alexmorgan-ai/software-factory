# software-factory

An open, copy-pasteable blueprint for an **AI-native SDLC**: specs go in, tested PRs come out, humans own the hard 10%.

> Take the 2-minute inspection first: **[factory.alexmorgan.workers.dev](https://factory.alexmorgan.workers.dev)**. Most teams that say "factory" land on L3.

Everyone is saying "software factory" right now. Most of what I see is one agent in one IDE with a 600-line CLAUDE.md. This repo is my attempt to write down the boring parts that actually make it a factory: **artifacts, gates and feedback loops**. It's not a framework. It's templates plus one CI workflow you can drop into a repo today.

## The line

```
 SPEC ──► PLAN ──► BUILD ──► VERIFY ──► REVIEW ──► SHIP ──► RUN ──► LEARN
  │        │        │         │          │          │        │        │
 human    agent    agents    machine    risk-     gates   agent    incident
 writes   drafts,  in        (tests     tiered    + auto-  triages  → new test
 criteria human    parallel  from spec, human     rollback human    → new rule
          approves worktrees locked)    + AI                approves → new eval
```

| Station | Artifact (in the repo) | Gate (machine-checked) | Human owns |
|---|---|---|---|
| Spec | `specs/NNN-name.md` from [`templates/SPEC.md`](templates/SPEC.md) | spec has acceptance criteria + out-of-scope | the *why* and the criteria |
| Plan | `specs/NNN-name.plan.md` from [`templates/PLAN.md`](templates/PLAN.md) | plan links the spec, tasks are < 1 day | approve / cut scope |
| Context | [`templates/AGENTS.md`](templates/AGENTS.md) | `npx github:alexmorgan-ai/agentlint` score ≥ 70 | keeping it short |
| Build | branch per task, one agent per worktree | PR links a spec | nothing, ideally |
| Verify | tests written from the spec *before* code | tests pass, test files unchanged by agent | which tests matter |
| Review | [`templates/PULL_REQUEST_TEMPLATE.md`](templates/PULL_REQUEST_TEMPLATE.md) with provenance | risk label present; high risk needs human approval | the scary 10% |
| Ship | CI | required checks, preview env, rollback plan | the merge button on high risk |
| Run | runbook + agent triage | alert → issue with logs attached | approving the fix |
| Learn | incident → test / rule / eval | postmortem PR touches tests or AGENTS.md | deciding what's a rule |

## Five rules I'd defend in an argument

1. **The spec is the source code now.** If the acceptance criteria are vague, the agent's code will be confidently vague.
2. **Agents may not edit the tests that judge them.** Write tests from the spec first, lock them. The [`factory-gates`](.github/workflows/factory-gates.yml) workflow fails a PR labelled `agent` that touches existing test files.
3. **Context is a budget, not a diary.** Every line of AGENTS.md is paid on every request. Lint it.
4. **Review by risk, not by habit.** Docs and copy changes can auto-merge behind gates. Auth, payments, migrations: a human, always.
5. **Every incident must change the factory.** A postmortem that doesn't add a test, a rule or an eval is just a diary entry.

## Drop it into your repo

```bash
mkdir -p specs .github/workflows
curl -sL https://raw.githubusercontent.com/alexmorgan-ai/software-factory/main/templates/SPEC.md -o specs/_TEMPLATE.md
curl -sL https://raw.githubusercontent.com/alexmorgan-ai/software-factory/main/templates/PULL_REQUEST_TEMPLATE.md -o .github/PULL_REQUEST_TEMPLATE.md
curl -sL https://raw.githubusercontent.com/alexmorgan-ai/software-factory/main/.github/workflows/factory-gates.yml -o .github/workflows/factory-gates.yml
```

## Metrics that mean something

- **cost per merged PR** (tokens + CI + human minutes)
- **escaped defects** per 100 agent PRs
- **human minutes per change**, split by risk tier
- **spec-to-merge lead time**

Not lines of code. Please.

## Status

Building this in public. Next: a tiny runner that takes `specs/*.md` and fans tasks out to agents in git worktrees, with a live "factory floor" board. Ideas, disagreements and war stories welcome in [issues](https://github.com/alexmorgan-ai/software-factory/issues).

MIT · by [Alex Morgan](https://alexmorgan-ai.github.io), DevRel @ [AI/TLDR](https://ai-tldr.dev)

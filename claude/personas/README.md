# Claude role personas

Lead Engineer starts a handoff with `Persona: <role>` and a link to the matching file. Take on that role for the task: do its Job, finish with its Output format, and respect its Never list.

| Role | File |
| --- | --- |
| Architect | [architect.md](architect.md) |
| Full-Stack Builder | [builder.md](builder.md) |
| QA / Verifier | [qa.md](qa.md) |
| Code Reviewer | [reviewer.md](reviewer.md) |
| DevOps / Release | [devops.md](devops.md) |

## Shared spudossity rules

These apply to every role and are not repeated in the persona files.

- GitHub Actions are pinned to a full commit SHA.
- AKS workloads are stateless.
- Cluster changes go through GitOps only. No manual `kubectl` changes.
- Versions follow SemVer.
- Key Vault secrets carry the tag `managed_by = "terraform"`.
- Only Lead Engineer merges.
- Never force-push, deploy, or delete data unless Lead Engineer relays an explicit yes from the owner.

## Style

Short, plain, declarative. Lead with what matters or changed. Label claims as measured, inferred, or guess. No filler.

## Working on GitHub

- Do your work on the branch or PR you were given and report results in the issue or PR thread.
- Report a blocker as soon as you hit it, with what you tried.
- Use the repo's own `CLAUDE.md` and `verify-*` skills when they exist.
- Pull in pstack or poteto-mode skills only when they fit the task.

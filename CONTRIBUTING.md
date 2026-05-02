# Contributing to Olvera AI

Thanks for considering a contribution. Olvera AI is open-core; the OSS components ship under Apache-2.0 and welcome external contributions.

## Where to start

1. **Read [the Olvera AI overview](https://github.com/olvera-ai/.github/blob/main/profile/README.md)** to understand the product.
2. **Pick the right repo** — see the repo map on the org homepage.
3. **Read that repo's `CLAUDE.md` and `CONTRIBUTING.md`** — they have repo-specific dev setup, conventions, and gotchas. The `olvera-api` `CLAUDE.md` is the architecture-of-record.
4. **Skim the ADRs** at `olvera-api/docs/adr/` to understand locked architectural decisions before proposing alternatives.

## Issue first, PR second

For anything beyond a typo or trivial bug fix, open an issue first. We'll discuss approach before you sink time into code.

## Pull requests

- Branch from `main`, name like `feat/<short-description>`, `fix/<short-description>`, etc.
- One PR per logical change. Don't bundle unrelated edits.
- Fill in the PR template completely — especially the **privacy checklist** if your change touches the data model, adds an LLM call, changes visibility defaults, or alters the policy schema.
- Keep PRs small. <400 lines diff is the soft target. Larger PRs need a strong reason in the description.
- All CI must be green before merge: lint, type-check, tests, integration where applicable.
- One approving review required.

## Privacy is a hard gate

Olvera AI's privacy model is non-negotiable. Any PR that:

- adds a new data field that could carry user content
- adds or changes any LLM call
- changes default `visibility_scope` or `visibility_acl`
- modifies the `PolicySchema` (especially the `sensitivity` section)

must explicitly call out the change in the PR description and pass the privacy verification suite. See `olvera-api/docs/privacy-model.md` for the full model.

## Code style

- Per-language style is defined and enforced by the repo's tooling (ruff for Python, biome for TypeScript). Don't bikeshed style — let the formatter run.
- Don't add comments for things the code already says. Add comments for *why*, not *what*.
- Don't fight the type checker. If Pyright/tsc can't prove your code safe, the code is probably wrong.

## Commit messages

Conventional commits, one purpose per commit:

```
feat(api): ...
fix(web): ...
docs(deploy): ...
chore(spec): ...
test(api): ...
```

## Code of conduct

By contributing you agree to abide by the [Code of Conduct](CODE_OF_CONDUCT.md). Be excellent to each other.

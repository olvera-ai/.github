<!--
Thanks for the PR. Please fill in everything below — empty sections will block review.
-->

## Summary

<!-- One paragraph: what changes, why. Link any related issue. -->

## Changes

<!-- Bullet list of the concrete changes. Keep it terse — the diff has the details. -->

-

## Privacy checklist

> Olvera AI's privacy model is non-negotiable. Tick every box that applies; for anything ticked, explain in **Privacy notes** below.

- [ ] This PR adds a new field on `item`, `source_ref`, `audit_log`, `policy_profile`, or any other table that stores user content
- [ ] This PR adds a new LLM call (any model, any provider, including local)
- [ ] This PR changes default `visibility_scope` or `visibility_acl` for any code path
- [ ] This PR modifies the `PolicySchema` (especially the `sensitivity` section)
- [ ] This PR adds or changes a Mem0 namespace pattern
- [ ] This PR adds or changes an OTel span attribute
- [ ] This PR introduces a new ingestion path (new connector, new webhook)
- [ ] This PR introduces a new outbound action (drafts, sends, posts)

### Privacy notes

<!-- Required if ANY box above is ticked. Explain the privacy implications and how the change preserves the non-negotiables in olvera-api/docs/privacy-model.md. -->

## Testing

<!-- How did you verify this works? -->

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated (where applicable)
- [ ] Privacy verification suite run locally — all green (required if any privacy box ticked)
- [ ] Manual test in self-host mode (or cloud mode if relevant)

## Documentation

- [ ] User-facing changes have a docs update in `docs/` (or `olvera-docs/` for cross-repo concerns)
- [ ] CHANGELOG.md updated under `[Unreleased]`
- [ ] If this changes the plugin contract, the `olvera-plugin-spec` PR is linked here

## Coordination

<!-- If this change requires PRs in other repos (cross-repo refactor, type generation, etc.), link them here in the dependency order they should merge. -->

-

## Anything else

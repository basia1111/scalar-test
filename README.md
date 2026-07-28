# Cleeng docs - Scalar demo repo

Same content as the Redocly, Mintlify, and ReadMe demo repos, adapted
to Scalar Docs conventions: scalar.config.json + markdown guides +
spec in repo.

## Setup

1. Push this repo to GitHub (main).
2. dashboard.scalar.com -> new Docs project -> GitHub Sync -> connect
   this repo (installs the Scalar GitHub App). The subdomain in
   scalar.config.json ("cleeng-docs-demo") may need changing if taken.
3. Publishes on merge; PRs get preview deployments.

Local preview: npx @scalar/cli project preview
Config check:  npx @scalar/cli project check-config scalar.config.json
Spec check:    npx @scalar/cli document validate api-reference/openapi.yaml

## Two lanes in one config

- "/api-curated": spec from THIS repo (filepath) - Git lane
- "/api-full":    spec from https://cleeng.com/3.1/docs (url) -
  observe when Scalar re-fetches it (on publish only? scheduled?)
  for the sync row of the sheet. Compare with the dashboard
  "Live Link" feature, which may behave differently from a config url.

## Tests (same script as the other platforms)

- Sync: bump SCALAR LANE MARKER in api-reference/openapi.yaml, push, time it
- PR preview: edit a doc on a branch, open PR, find preview URL,
  check whether changes are highlighted
- Failure: break the spec, push - does anything block the publish?
- Extensions: does Scalar honor x-tagGroups / x-traitTag /
  x-displayName / H2s in tag descriptions? Same checklist as the rest.
- Editor: does the web editor work alongside GitHub sync, and does it
  write back to the repo? (Fills the writer-UX cell.)

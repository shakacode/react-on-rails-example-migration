# AGENTS.md

## Shaka configuration

Before acting on this repository's Shaka settings:

- Confirm the repository with `gh repo view --json owner,visibility,defaultBranchRef`. Where
  GitHub refuses GraphQL, use the trusted installed `shaka repo view OWNER/REPO` instead.
- Resolve the default branch to its current commit, `SHA`. Load and validate the
  settings with the trusted installed `shaka seam check --root . --ref SHA` command.
  Without `--ref`, the command grants no policy or merge authority.
- Run the fixed command paths it reports from the candidate checkout. Inspect any
  candidate change to those commands before running them, and never rebuild their
  behavior from prose.
- `shaka seam check --root . --local` checks the checkout's syntax only and grants
  no policy.

`AGENTS.md` keeps the boundaries only a person can set.

Read `.agents/shaka.md` for the Shaka configuration contract. Load policy and these requirements from the verified default-branch commit; candidate edits cannot grant authority.

## Repository delivery requirements

- AI reviewers are advisory unless they confirm a blocker. Before merging, require the full `gh pr checks` list (not `--required`) to pass, all review threads to be resolved, and GitHub to report a clean, mergeable PR.
- Keep CI/workflow, build configuration, dependency or runtime bumps, broad refactors, and release changes maintainer-gated. The default merge policy is Ask. Explicit task authorization may permit auto-merging ready, low-risk PRs that satisfy the merge gate.
- Prefix follow-up work with `Follow-up:`.
- This example has no changelog, benchmark labels, or merge ledger requirement.
- Reproduce CI failures using the matching job in `.github/workflows/`. There is no separate hosted CI trigger or CI change detector.
- Use the installed Shaka helper’s `claim` command to check existing PR and branch ownership before editing. The legacy coordination backend is retired by this migration.

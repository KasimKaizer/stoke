# Issue tracker: GitHub

Issues and specs live in GitHub Issues. Use the `gh` CLI.

## Repository

Target: KasimKaizer/stoke

Before creating issues, verify the repository with
`gh repo view --json nameWithOwner`.

## Conventions

- Create: `gh issue create --title "..." --body "..."`
- Read: `gh issue view <number> --json number,title,body,labels,comments`
- List: `gh issue list --state open`
- Comment: `gh issue comment <number> --body "..."`
- Label: `gh issue edit <number> --add-label "..."`
- Remove label: `gh issue edit <number> --remove-label "..."`
- Close: Post an explanation before running `gh issue close <number>`.

Use heredocs for multiline issue bodies.

## Dependencies

Use native GitHub issue relationships.

- Sub-issue: `gh issue create --parent <parent>`
- Blocked by: `gh issue edit <child> --add-blocked-by <blocker>`

A ticket is unblocked when all its blockers are closed.

## Pull requests as a triage surface

**PRs as a request surface: no.**

## Publishing and fetching

When a skill asks to publish to the issue tracker, create a GitHub issue.
When a skill asks to fetch a ticket, read the issue and its comments.

## Wayfinding

Use a `wayfinder:map` issue with linked sub-issues.
Label child tickets by type: research, prototype, grilling, or task,
using the `wayfinder:` prefix.

Select the first open, unassigned child without open blockers.
Claim it with `gh issue edit <number> --add-assignee @me`.

When resolved, comment with the outcome, close the issue,
and update the map's decisions.

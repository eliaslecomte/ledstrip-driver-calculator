---
name: apply-guidelines
description: Check completed LED strip driver calculator changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] Moving a slider updates the result, and reloading the `?code=` URL
      restores it. Existing shared URLs keep working.
- [ ] An incomplete input shows the hint text, not `0` or `NaN` watts.
- [ ] React stays on 18 and Node on 24.
- [ ] The diff has no unrelated formatting from `npm run format`.

## Checks

Confirm that the checks relevant to the change passed: `mise exec -- npm run
build`, then the slider and URL check with `npm run serve`. `npm test` is a
placeholder.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.

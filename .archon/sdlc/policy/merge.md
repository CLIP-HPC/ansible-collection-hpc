# Merge queue policy

Additions to the SDLC pack's default merge policy.

- **Required reviews come first.** `vbc-factory-review-gate` hands a pull request to
  this queue only once GitHub reports its required reviews as given at its head. A
  pull request whose GitHub review decision is `REVIEW_REQUIRED` or
  `CHANGES_REQUESTED` is never asked about for a merge. When a run finds one anyway,
  for example after a push dismissed an approval, it ends waiting, without a `merge`
  ask, and names the reviews still missing.

<!-- factory:profile:end -->

## This repository

- **Reviews.** `main` requires one approving review; code-owner review is not
  required, and no status check is required by branch protection. The ready gate's
  `ci / check` and this review are what a merge waits for.

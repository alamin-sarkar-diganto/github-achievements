# Merging Without Review — When It Makes Sense

Merging a pull request without a review (sometimes called a "YOLO merge")
skips the second pair of eyes that normally catches bugs, unclear naming,
and missing tests. It is risky on shared or production code, but there are
situations where it is a reasonable, deliberate choice:

## Reasonable cases

- **Solo projects** — you are the only contributor, so there is no reviewer
  available; the PR still gives you a clean diff to re-read before merging.
- **Documentation-only changes** — typos, README updates, and notes like
  this one cannot break a build.
- **Urgent hotfixes** — production is down and waiting for a review would
  cost more than the risk of the fix; follow up with a post-merge review.
- **Trivial, mechanical changes** — version bumps, formatting, or generated
  files where the diff is predictable.

## When to always get a review

- Changes to authentication, payments, or data deletion paths.
- Large refactors touching many files.
- Anything you wrote while tired or rushed — exactly when mistakes slip in.
- Code other people depend on, where a surprise change breaks their work.

## Safer habits if you merge solo

1. Open the PR anyway and read your own diff top to bottom.
2. Let CI finish green before merging.
3. Keep the change small so it is easy to revert.
4. Write a clear commit message explaining *why*, not just *what*.

The goal is not to avoid review forever — it is to match the amount of
process to the amount of risk in the change.

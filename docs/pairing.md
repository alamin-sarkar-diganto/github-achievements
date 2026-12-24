# Pairing notes

Co-authored commits credit everyone who worked on a change together.

## How it works

Add a trailer at the end of the commit message, after a blank line:

```
Co-authored-by: Name <email@example.com>
```

GitHub reads the trailer and shows both authors on the commit and in the
pull request. The email should match the co-author's GitHub account
(or their `users.noreply.github.com` address) so the credit links to
their profile.

## When to use it

- Pair programming sessions where two people wrote the code together
- A fix suggested in review that the reviewer essentially authored
- Mob programming with several trailers, one per person

Keep the subject line about the change itself; the trailers only carry
authorship, not description.

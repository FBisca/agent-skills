---
name: gh-pr-create
description: Open a GitHub pull request or submit a branch for review.
---

# Open a GitHub pull request

1. **Preflight.** Run `gh auth status`, `git branch --show-current`, and `git status --short`.
   If unauthenticated, ask the user to run `gh auth login`. Stop on `main`, `develop`, or detached HEAD;
   use a feature branch. If the working tree is dirty, ask whether to commit first.
2. **Choose the base.** Use the branch the user specified, otherwise `main`. Ask only if that base
   doesn't exist in the target repository.
3. **Review and push.** Fetch the base if needed. Read `git log origin/<base>..HEAD --oneline` and
   `git diff origin/<base>...HEAD --stat`. Push the head with `git push -u origin "$HEAD_BRANCH"`.
4. **Write the PR.** Use a Conventional Commit title (`type(scope): imperative summary`). Explain what
   changed, why, and how it was verified. Write the body to a unique temp file with a file-writing tool
   or `printf`. If applying a label, verify it exists with `gh label list`.
5. **Open it.** Run the command below without asking for wording approval. If the body is malformed,
   fix the file and keep using `--body-file`. After creation, delete the temp file and report the PR URL.

```bash
gh pr create --base "$BASE" --head "$HEAD_BRANCH" --title "$TITLE" --body-file "$BODY_FILE"
```

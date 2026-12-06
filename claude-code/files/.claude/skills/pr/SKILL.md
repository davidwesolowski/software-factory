---
name: pr
description: Create the pull request for the current branch, or update the existing one, with a short, visual description written for the reviewer — why, what, the hard part of the diff as a diagram or pseudocode, before/after evidence that it works, and the merge danger (one-way or two-way door, blast radius).
disable-model-invocation: true
argument-hint: "[draft] [#issue]"
---

# Create or update a pull request

Open a PR whose description lets a reviewer understand the change in two minutes and know where to look. The description is a map of the diff, not a retelling of it: the reviewer will read the code anyway, so spend words only on what the code can't say quickly. That means the reason, the shape and the risky parts.

Always read [PR-FORMAT.md](PR-FORMAT.md) before writing, and don't expand the body beyond it. Write the title and body in English, whatever language the code, issue or conversation uses.

## 1. Find the change

- `git fetch origin`, then find the base: the branch the user named, else the remote's default branch (`gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`).
- `gh pr view --json number,url,title,baseRefName,body 2>/dev/null` tells you whether this branch already has a PR. If it does, you are **updating** it: keep the title unless it's wrong, and rewrite the body.
- On the default branch with work to ship: create a branch first (`git switch -c <type>/<short-slug>`). Never push to the default branch.
- Uncommitted work: commit only the files that belong to this change, by explicit path (never `git add -A`), following the repo's commit message style (check `git log`). Leave unrelated files alone and mention them in your report. If it isn't clear which files belong, ask the user.

## 2. Gather only what explains the change

- The whole diff from the merge-base: `git diff $(git merge-base origin/<base> HEAD)...HEAD`, plus `git log --oneline origin/<base>..HEAD`.
- The issue, if there is one: from the argument, the branch name or the commit messages. Read it with `gh issue view <n>`.
- Enough surrounding code to understand behaviour and ownership. If the repo has a glossary or CLAUDE.md, use its terms.
- Evidence that the change works, the strongest you can get (see Evidence in PR-FORMAT.md):
  - for a visual change, before and after screenshots, if this conversation has them or the repo commits images (snapshots, golden files) that the diff changes;
  - otherwise the test that proves the new behaviour. To show its "before", run it on the base branch in a throwaway worktree (`git worktree add $TMPDIR/pr-base origin/<base>`, removed afterwards), never by switching this checkout.
- Which checks ran, from this conversation or CI (`gh pr checks`). Never claim a check you didn't see pass. If nothing says the project's checks passed, run them (find them in CLAUDE.md, the CI config or the package scripts).
- What survives a revert and what the change could break, for **Merge danger**: migrations, deleted or rewritten data, files written outside the repo, public APIs and formats others read.

## 3. Find the hard part

Before writing anything, answer one question: **what will the reviewer struggle with?** Usually it's one of these:

- a new or changed data shape (a stored format, an API contract, a type that several layers share);
- control or data flow that crosses files or processes;
- an algorithm or rule that's easy to get subtly wrong;
- a responsibility moving between files.

That part gets a view in **How it works**, from the catalogue in PR-FORMAT.md. Everything else gets one bullet or nothing. If nothing is hard to follow (a refactor, a rename, a dependency bump, a config or copy change), leave **How it works** out.

## 4. Write and publish

- **Title:** a short phrase naming the user-visible change, or the refactor's goal.
- **Body:** follow PR-FORMAT.md. Write it to a scratch file outside the repo, for example `$TMPDIR/pr-body.md`.
- Push with `git push -u origin <branch>`, only this branch.
- Create the PR with `gh pr create --base <base> --title "<title>" --body-file <file>`, adding `--draft` when the arguments say draft. To update an existing one, use `gh pr edit <n> --body-file <file>`.
- Confirm it landed: `gh pr view <n> --json body --jq .body | head -5`.

## 5. Report

Give the PR link, one sentence on what the description highlights as the hard part, and the door and blast radius. Also name:

- anything you left uncommitted;
- any check you didn't run;
- screenshot placeholders the user still has to fill. `gh` can't upload images, so the user drags them into the PR on GitHub.

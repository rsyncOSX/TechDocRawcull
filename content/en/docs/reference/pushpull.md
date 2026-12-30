+++
aliases = ["/docs/pushpull/"]
weight = 50
author = "Thomas Evensen"
title = "Repository Git Workflow"
date = "2026-04-19"
tags = ["git"]
categories = ["technical details"]
reviewed_commit = "de69823f0732a976e574f6198c9cd54f6dad11fb"
reviewed_version = "3.5.6"
reviewed_build = 499
reviewed_on = "2026-12-30"
review_scope = "Read in full against the source at 3.5.6 build 499 and rewritten as a learning chapter. Earlier reviews are in the review record."
+++

# Repository Git Workflow: Linear History

**You will learn** how a change moves from a branch to `main` and to a tagged build, with a history that is one straight line.

**Why a straight line?** With merge commits, *what was in build 499?* can have several answers. In a straight line it has one: everything up to the tag. `git bisect` then finds the commit that broke something in a few steps: 256 commits need 8 tests.

## The whole flow

```mermaid
flowchart LR
  B["Work on a branch"] --> R["Rebase on main"]
  R --> F["Fast-forward main"]
  F --> T["Tag the build"]
  T --> C["make release-check"]
```

RawCull uses one branch per version, for example `version-3.5.6`, and one tag per **build**, for example `v3.5.6-499`. Several builds can share a version, so the version alone cannot name a commit.

## 1. Work on a branch

```bash
git switch -c <new-branch>
```

```bash
git push --set-upstream origin <new-branch>
```

Look at the change, stage it and commit. Commit small steps.

```bash
git status
```

```bash
git add <files>
```

```bash
git commit -m "Close comparisons with Escape"
```

Write the title as an order, and name what changed. *update* tells the next reader nothing.

The `claude` command can suggest a title from the staged change. Read it before you use it:

```bash
git diff --staged | claude -p 'Write a short imperative commit title. Output only the title.'
```

```bash
git push
```

## 2. Keep the branch current

If `main` has moved, put your commits on top of it:

```bash
git fetch origin
```

```bash
git rebase origin/main
```

Rebase makes new commits with new hashes. If the branch was already pushed, push it with a lease. That fails if somebody else has pushed in the meantime, where `--force` would delete their work:

```bash
git push --force-with-lease
```

## 3. Move main forward

```bash
git switch main
```

```bash
git pull --ff-only
```

```bash
git merge --ff-only <your-branch>
```

```bash
git push origin main
```

`--ff-only` moves `main` to the last commit of the branch, or stops. If it stops, `main` has a commit that the branch lacks. Go back to step 2.

Do not use the merge button of a pull request for this. All its choices give `main` other commits than the branch.

## 4. Tag the build

Raise `CURRENT_PROJECT_VERSION` in the Xcode project first. Then tag the commit you will build:

```bash
git tag -a v3.5.6-499 -m "RawCull 3.5.6 (499)"
```

```bash
git push origin v3.5.6-499
```

Look at the result. One line should show `main`, `origin/main` and the tag:

```bash
git log -1 --oneline --decorate
```

The release check stops unless the worktree is clean and the tag for this version and build points to the current commit:

```bash
make release-check
```

### When a tag must move

If you find a mistake after tagging but **before** the build is uploaded, commit the fix and move the tag:

```bash
git tag -f -a v3.5.6-499 -m "RawCull 3.5.6 (499)"
```

```bash
git push -f origin v3.5.6-499
```

If anybody has the build, do not move the tag. Raise the build number and make a new one. A moved tag also makes old notes wrong: *checked at `v3.5.6-499`* then means another commit. That is why the [review record]({{< relref "/docs/reference/update.md" >}}) writes the commit and not only the tag.

## 5. Remove the branch

```bash
git branch -d <your-branch>
```

```bash
git push origin --delete <your-branch>
```

`-d` refuses if the branch is not merged. That is a useful last check.

## Look before you act

`git fetch` only updates what you know about the server. It never changes your files, so it is always safe.

| Question | Command |
| --- | --- |
| Am I ahead or behind? | `git status` |
| Which commits on the server do I lack? | `git log main..origin/main` |
| Which of my commits are not on the server? | `git log origin/main..main` |
| How do the files differ? | `git diff main origin/main` |
| Is the history straight? | `git log --oneline --graph --decorate` |

Read `A..B` as *in B, but not in A*. In a straight history the graph has one column.

## When something is wrong

| Message or problem | Cause | Do |
| --- | --- | --- |
| *no tracking information* | The branch has no upstream | `git branch --set-upstream-to=origin/<branch>` |
| *Not possible to fast-forward* | Both sides have new commits | Rebase, step 2 |
| *Permission denied (publickey)* | GitHub does not know your SSH key | Add the key, see below |
| The last commit is not signed | Signing was off or failed | `git commit --amend --no-edit -S`, then push with a lease |
| Signing hangs | The agent is stuck | `gpgconf --kill gpg-agent` |

## Set up a new Mac

Identity:

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "you@example.com"
```

A straight history by default:

```bash
git config --global pull.rebase true
```

```bash
git config --global merge.ff only
```

```bash
git config --global push.autoSetupRemote true
```

Signing. List your keys, and use the 16 characters after the `/` on the `sec` line, without `0x`:

```bash
gpg --list-secret-keys --keyid-format LONG
```

```bash
git config --global user.signingkey <YOUR_KEY_ID>
```

```bash
git config --global commit.gpgsign true
```

```bash
git config --global tag.gpgSign true
```

SSH. Copy the **public** key, the file that ends in `.pub`, and add it on GitHub under **Settings › SSH and GPG keys**:

```bash
pbcopy < ~/.ssh/id_ed25519.pub
```

```bash
ssh -T git@github.com
```

The answer should greet you by user name. If a repository uses `https://`, change it:

```bash
git remote set-url origin git@github.com:<user>/<repo>.git
```

## Rules to keep

1. **Never rewrite `main`.** Rebase and force belong on your own branch.
2. **One tag per build, on the exact commit you built.**
3. **`--force-with-lease`, not `--force`.**
4. **Look at `git diff --staged` before every commit.** It is the last cheap moment to find a mistake.


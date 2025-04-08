---
title: Git Snippets
parent: Cheatsheets
layout: default
nav_enabled: true
---

# Git Cheatsheet

## Useful Aliases

Alias for graphing commit history:
```sh
git config --global alias.graph "log --all --graph --decorate --oneline"
```

Alias for showing one-liner commit history:
```sh
git config --global alias.lon "log --decorate --oneline"
```

## For Debugging

Search for files containing text:
```sh
git grep 'the text to search'
```

Show changes made in a commit:
```sh
git show <commit-hash>
```

Show historical changes made to a file, including who made the changes:
```sh
git annotate <filename>
```

## Cherry-pick commits from another branch

**Make sure you are on the target branch**. Apply commits from hash1 to hash2, inclusive, to the current branch.

```sh
git cherry-pick <hash1>^..<hash2>
```

## Remove all branches other than main

```sh
git branch | grep -v "main" | xargs git branch -D
```

## Pull all remote branches to local

```sh
git fetch --all && \
for branch in $(git branch -r | grep -v '\->'); \
do git branch --track "${branch#origin/}" "$branch" 2>/dev/null; \
done && \
git pull --all
```

## Github CLI - Create a repo and push to remote

[Github CLI](https://cli.github.com/manual)

```sh
gh repo create <my-project> --<public|private> --source=. --remote=upstream
```

## Tutorials

- [Code Refinery tutorial](https://coderefinery.github.io/git-intro/)

- [Atlassian tutorial](https://www.atlassian.com/git/tutorials)

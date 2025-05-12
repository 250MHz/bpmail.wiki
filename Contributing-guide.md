This page describes how to report issues and contribute code.

## Contents
* [Reporting issues](#reporting-issues)
* [Code contributions](#code-contributions)
  * [Workflow](#workflow)
  * [Rebasing onto `main`](#rebasing-onto-main)
  * [Commit message guidelines](#commit-message-guidelines)

## Reporting issues
Before reporting issues on the [Issues page](https://github.com/250MHz/bpmail/issues), please check that:
* The issue applies to the most recent version on the `main` branch
* The issues is not a duplicate report

If you're reporting a bug, the "bug report" template will have more instructions on describing your environment and what information to include.

## Code contributions
### Workflow
1. [Fork](https://github.com/250MHz/bpmail/fork) the bpmail repository on GitHub.
2. `git clone` your fork locally
3. Create a branch with `main` as the start-point branch.
   ```
   $ git checkout -b my-branch main
   ```
   Do not work directly on the `main` branch. This will make it easier to sync changes made in the original repository with your fork.
4. Make your changes. Follow the guidelines in the [[development guide|Development-guide]].
5. Separate each logical change into a separate commit. Each commit should make an easily understood change. Ideally, bpmail should compile without warnings or errors and all regression tests should pass at each commit. This makes it easier for tools like `git bisect` to track down bugs.
   1. The project uses a fast-forward merging style, so your commits will be directly copied and applied to `main`.
6. Open a [pull request](https://github.com/250MHz/bpmail/pulls) on GitHub.

### Rebasing onto `main`
If changes are made to the `main` branch after you forked the repository, then you must resolve any conflicts with `main` before your branch can be merged by rebasing it onto the most recent commit on the upstream `main` branch.

#### Configuration
Configure a remote repository for a fork can be done immediately after cloning. Assuming that your fork's remote is named `origin`, add the bpmail repository as `upstream`:
```
$ git remote add upstream git@github.com:250MHz/bpmail.git
```

The project tries to avoid merge commits to have a linear history. Specify that only fast-forward merges are allowed:
```
$ git config merge.ff only
$ git config pull.ff only
```

#### Updating your branch
Pull new commits to your fork's `main` branch from `upstream`:
```
$ git switch main
$ git pull upstream main
```

Assuming that your branch's name is `my-branch`, rebase the branch onto `main`:
```
$ git switch my-branch
$ git rebase main
```

Push your updated branch:
```
$ git push -u origin my-branch
```

If your updated branch changes the history in the remote, use the `--force-with-lease` option with `git push`.

### Commit message guidelines
<!-- Taken from https://docs.freebsd.org/en/articles/committers-guide/#commit-log-message -->
* Start with a single-line subject that summarizes the changes.
* Keep the subject lines short. Aim to stay below 63 characters, but ideally limit yourself to around 50.
* Prefix the subject line with a component, if applicable.
  * If the commit applies to a specific component, then you can prefix the subject line with the component name and a colon. For example:\
    `bpmailrecv.1: Fix typo in description`
* Capitalize the first letter of the subject.
  * This does not apply to the prefix.
* Do not end the subject line with punctuation
* Separate the subject and body with a blank line.
* Wrap the body of the message at 72 columns unless it breaks a reference like a URL.
* Use the present tense, imperative mood:\
  ✓ `bpmailrecv.1: Fix typo in description`\
  ✗ `bpmailrecv.1: Fixed typo in description`\
  ✗ `This change fixed the typo in bpmailrecv.1`\
  ✗ `typo fixed`
* A message may contain references, but the message should contain all relevant information in case those references become unavailable in the future.
  * When referring to a previous commit, include the commit hash and the subject line of the commit (or another suitable brief reference).
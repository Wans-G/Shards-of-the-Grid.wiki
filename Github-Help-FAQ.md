This document was created for other purposes, but could be helpful for learning how to use git commands and how to use jetbrain's IDE's versions of git commands.

[FAQ_GIT.pdf](https://github.com/user-attachments/files/17939687/FAQ_SWD.pdf)


To do a proper review make sure you actually checkout the pull request and run it locally. Both the tests and the dev server
## Fetch Pull Request
To fetch the pull request, use:

```bash
git fetch origin pull/<number>/head:<branch-name>
```

- Replace `<number>` with the pull request number.
- Replace `<branch-name>` with a local branch name you'd like to use.

For example, if the pull request number is `123` and you want to name your branch `pr-123`:

```bash
git fetch origin pull/123/head:pr-123
```

##  Check Out the Pull Request (branch)
Switch to the branch:

```bash
git checkout <branch-name>
```

Example:

```bash
git checkout pr-123
```
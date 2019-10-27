## Working with Git

You may choose to use the command line or a suitable GUI app like [SourceTree](https://www.sourcetreeapp.com/).
This living document is to help streamline the setup and confusion with Git, and to outline the various commands
that you will be using while contributing to the developmental side of things. This tutorial is not meant to be exhaustive, Git is a powerful tool with lots of features, take your time in learning it and do not rush 😃 

## Cloning the repository

First time starting out? Start with cloning the repository onto your filesystem:
`git clone https://github.com/Seul-L/designdotlocal.git`

## Updating branches

Ensure the local copy of `master` is always up-to-date on your local machine: `git pull` \
This command will do two things:
- fetch the changes from remote
- merge it into your local copy of the branch

When merge conflicts arise (which is inevitable), use a merge-tool to help resolve the conflicts.
There are several great assistant tools out there, for example VSCode has one built-in.

## Creating new branches

Never work directly off the `master` branch (and never push to `master`, always branch off `master`:

- `git branch [branch_name]`   -> creates the new branch (run this command while you are in `master`)
- `git checkout [branch_name]` -> switches your workspace to the new branch

Or you can run this shortcut command:

- `git checkout -b [branch_name]` -> creates new branch and switches your workspace to that newly created branch

## Staging and committing changes

There's a two step process to "saving" your changes to the repository.
1. Staging the files that have been changed: `git add --all` or individually add files `git add [filename]`
2. Committing those staged changes: `git commit`

Committing will involve writing a message outlining everything you did.
Learn how to write great commit messages from this [article](https://chris.beams.io/posts/git-commit/).

**Important Notice**:

When running `git commit` the default editor that will open is Vim. Unless you are comfortable with Vim it's advisable that you switch your default editor to something you're more comfortable with.

Changing the default editor: `git config --global core.editor "[program_name]"`

## Pushing changes to Github

After staging and committing files, your local copy of the branch will be N number of commits ahead of the remote (or upstream branch). How it works is that you have a local branch and an upstream branch it points to. If the upstream branch does not exist, then you must first create one before being able to push it. Try to use the same name for the local and the upstream branch so that it avoids confusion.

Creating an upstream branch then pushing to it: `git push --set-upstream origin [local_branch_name]`

Pushing changes: `git push origin [branch_name]` or simply `git push` (you may omit the remote and branch name, Git will figure it out)

## Merging out-of-date branch
One scenario is that `master is up-to-date` but not the current branch that you are working on. You won't be able to create a Pull Request (PR) if your branch is out-of-date, you must merge it with the recent changes.

Merge change: `git merge master` (from the current branch you are working on)
If you're unlucky, you will have to sit through and resolve all of the merge conflicts that arise 😭 

## Other useful commands to run
A useful command to run frequently is `git status`. This command will inform you about:
- Untracked files that should be tracked by Git
- Unstaged file(s) changes
- Staged file(s) changes
- Your current workspace branch

## Creating a Pull Request
The `master` is only ever updated through a PR. Please do not push directly to `master`, there will be safeguards in place to avoid accidentally doing that. The better option is to create a new upstream branch, push changes to Github and then create a PR merging changes back into `master`. Add a developer to review the changes and have them approve it. After they approve you may `squash and merge` your changes to `master`.


Git & GitHub Tutorial - Complete Command Reference
==================================================

Based on Kunal Kushwaha's "Git & GitHub Full Course for Beginners" playlist. This document covers all fundamental Git commands and workflows for beginners and intermediate users.

.. contents:: Table of Contents
   :local:
   :depth: 2

Installation and Setup
======================

- Check if Git is installed:

  ``git --version``

- Configure user name (global):

  ``git config --global user.name "<Your Name>"``

- Configure email (global):

  ``git config --global user.email "<your.email@example.com>"``

- Configure user name (local, for current repo only):

  ``git config user.name "<Your Name>"``

- View all configuration settings:

  ``git config --list``

- View global configuration:

  ``git config --global --list``

Git Basics
==========

Repository Initialization
--------------------------

- Initialize a new Git repository:

  ``git init``

- Clone an existing repository:

  ``git clone <repository-url>``

- Clone a repository into a specific directory:

  ``git clone <repository-url> <directory-name>``

Checking Status and Viewing Changes
------------------------------------

- Check the status of your working directory:

  ``git status``

- Get a shorter status format:

  ``git status -s``

- View unstaged changes in files:

  ``git diff``

- View staged changes:

  ``git diff --staged``

- View changes for a specific file:

  ``git diff <file-name>``

Staging and Committing
----------------------

- Stage all changes:

  ``git add .``

- Stage specific file(s):

  ``git add <file-name>``

- Stage multiple files:

  ``git add <file1> <file2> <file3>``

- Stage all modified files (not new untracked files):

  ``git add -u``

- Unstage a file (keep changes):

  ``git reset <file-name>``

- Unstage all files:

  ``git reset``

- Create a commit with a message:

  ``git commit -m "<commit-message>"``

- Create a commit with detailed message (opens editor):

  ``git commit``

- Stage and commit in one step (only for modified, not new files):

  ``git commit -am "<commit-message>"``

- Amend the last commit (add to it or change message):

  ``git commit --amend``

- Amend commit message only:

  ``git commit --amend -m "<new-message>"``

Viewing History
---------------

- View commit history:

  ``git log``

- View commit history in one line per commit:

  ``git log --oneline``

- View last N commits:

  ``git log -n <number>``

- View commits in the last N days:

  ``git log --since="<N> days ago"``

- View commits with graph visualization:

  ``git log --oneline --graph --decorate --all``

- View commits for a specific file:

  ``git log <file-name>``

- View commit with changes:

  ``git log -p``

- Show a specific commit:

  ``git show <commit-hash>``

- Show changes in a specific commit:

  ``git show <commit-hash>:<file-name>``

Branching
=========

Creating and Listing Branches
------------------------------

- Create a new branch (local):

  ``git branch <branch-name>``

- Create a new branch and switch to it (recommended):

  ``git switch -c <branch-name>``

  or with older Git versions:

  ``git checkout -b <branch-name>``

- List local branches:

  ``git branch``

- List all branches (local and remote):

  ``git branch -a``

- List remote branches:

  ``git branch -r``

- Create a branch from a specific commit:

  ``git branch <branch-name> <commit-hash>``

Switching Branches
------------------

- Switch to an existing branch:

  ``git switch <branch-name>``

  or with older Git versions:

  ``git checkout <branch-name>``

- Switch to the previous branch:

  ``git switch -``

  or:

  ``git checkout -``

- Switch and create a branch if it doesn't exist:

  ``git switch -c <branch-name>``

Renaming Branches
-----------------

- Rename a branch (current or specified):

  ``git branch -m <new-branch-name>``

- Rename a specific branch:

  ``git branch -m <old-branch-name> <new-branch-name>``

- Rename a branch and push to remote:

  ``git push origin -u <new-branch-name>``

  ``git push origin --delete <old-branch-name>``

Deleting Branches
-----------------

- Delete a local branch (safe - prevents accidental deletion):

  ``git branch -d <branch-name>``

- Force-delete a local branch:

  ``git branch -D <branch-name>``

- Delete a remote branch on ``origin``:

  ``git push origin --delete <branch-name>``

  or:

  ``git push origin :<branch-name>``

Merging
=======

Basic Merging
-------------

- Merge another branch into the current branch:

  ``git merge <branch-name>``

  (Make sure you are on the branch you want to receive the changes, e.g. ``main``.)

- Create a merge commit even if the merge could fast-forward:

  ``git merge --no-ff <branch-name>``

- Abort an in-progress merge:

  ``git merge --abort``

- View merged branches:

  ``git branch --merged``

- View unmerged branches:

  ``git branch --no-merged``

Resolving Merge Conflicts
--------------------------

When Git cannot automatically merge branches:

1. Open the conflicted files and look for conflict markers (``<<<<<<<``, ``=======``, ``>>>>>>>``).
2. Manually resolve the conflicts by editing the file.
3. Stage resolved files:

   ``git add <file>``

4. Complete the merge:

   ``git commit``

   or:

   ``git merge --continue``

Rebasing
--------

- Rebase the current branch onto another branch:

  ``git rebase <branch-name>``

- Interactive rebase (allows squashing, reordering, editing commits):

  ``git rebase -i HEAD~<number-of-commits>``

  Example (rebase last 3 commits):

  ``git rebase -i HEAD~3``

- Abort a rebase:

  ``git rebase --abort``

- Continue after resolving conflicts:

  ``git rebase --continue``

Remote Repositories
===================

Managing Remotes
----------------

- View remote repositories:

  ``git remote``

- View remote repositories with URLs:

  ``git remote -v``

- Add a new remote:

  ``git remote add <remote-name> <repository-url>``

- Remove a remote:

  ``git remote remove <remote-name>``

- Rename a remote:

  ``git remote rename <old-name> <new-name>``

- Change the URL of a remote:

  ``git remote set-url <remote-name> <new-url>``

- View details of a remote:

  ``git remote show <remote-name>``

Fetching and Pulling
---------------------

- Fetch updates from remote (downloads without merging):

  ``git fetch``

- Fetch from a specific remote:

  ``git fetch <remote-name>``

- Fetch all remotes:

  ``git fetch --all``

- Pull updates from remote (fetch + merge):

  ``git pull``

- Pull from a specific remote and branch:

  ``git pull <remote-name> <branch-name>``

- Pull with rebase instead of merge:

  ``git pull --rebase``

Pushing
-------

- Push commits to remote:

  ``git push``

- Push to a specific remote and branch:

  ``git push <remote-name> <branch-name>``

- Push and set upstream (tracking):

  ``git push -u origin <branch-name>``

- Push all branches:

  ``git push --all``

- Push all tags:

  ``git push --tags``

- Force push (use with caution):

  ``git push --force``

- Delete a remote branch:

  ``git push origin --delete <branch-name>``

Undoing Changes
===============

Undoing Staged Changes
----------------------

- Unstage a file (keep changes in working directory):

  ``git reset <file-name>``

- Unstage all files:

  ``git reset``

Undoing Commits
---------------

- Reset to a previous commit (keep changes as unstaged):

  ``git reset --soft <commit-hash>``

- Reset to a previous commit (keep changes as untracked):

  ``git reset --mixed <commit-hash>``

  (This is the default behavior of ``git reset``)

- Reset to a previous commit (discard all changes):

  ``git reset --hard <commit-hash>``

- Revert a specific commit (creates a new commit that undoes changes):

  ``git revert <commit-hash>``

- Revert multiple commits:

  ``git revert <commit-hash1> <commit-hash2>``

Temporarily Saving Changes
---------------------------

- Stash current changes (save them temporarily):

  ``git stash``

- Stash with a message:

  ``git stash save "<stash-message>"``

- View list of stashes:

  ``git stash list``

- Apply the most recent stash (keep it in stash):

  ``git stash apply``

- Apply a specific stash:

  ``git stash apply stash@{<number>}``

- Pop the most recent stash (remove it from stash):

  ``git stash pop``

- Drop a stash:

  ``git stash drop stash@{<number>}``

- Drop all stashes:

  ``git stash clear``

GitHub Integration
==================

SSH Keys Setup
--------------

Generate SSH key for authentication:

1. Generate a new SSH key:

   ``ssh-keygen -t rsa -b 4096 -C "<your.email@example.com>"``

2. View the public key:

   ``cat ~/.ssh/id_rsa.pub``

3. Add the key to your GitHub account (GitHub Settings → SSH and GPG keys).

Creating and Collaborating
---------------------------

- Fork a repository (GitHub web UI):

  Click the "Fork" button on the repository page.

- Clone your fork:

  ``git clone <your-fork-url>``

- Add upstream remote (to sync with original repo):

  ``git remote add upstream <original-repo-url>``

- Fetch from upstream:

  ``git fetch upstream``

- Sync your fork with upstream:

  ``git merge upstream/main``

  or with rebase:

  ``git rebase upstream/main``

Creating Pull Requests
----------------------

1. Push your branch to your fork:

   ``git push -u origin <branch-name>``

2. Create a PR using the GitHub web UI:

   - Go to the original repository, click "New Pull Request"
   - Select your fork and branch
   - Add title and description, then click "Create Pull Request"

3. Create a PR using GitHub CLI (``gh``):

   - Interactive:

     ``gh pr create --base main --head <branch-name>``

   - Auto-fill from commits:

     ``gh pr create --fill --base main --head <branch-name>``

   - Open in browser:

     ``gh pr create --web --base main --head <branch-name>``

4. Check out a PR locally:

   ``gh pr checkout <pr-number>``

5. Merge a PR from the CLI:

   ``gh pr merge <pr-number> --merge``

   ``gh pr merge <pr-number> --squash``

   ``gh pr merge <pr-number> --rebase``

Tagging
=======

- Create a lightweight tag:

  ``git tag <tag-name>``

- Create an annotated tag (with message):

  ``git tag -a <tag-name> -m "<tag-message>"``

- View all tags:

  ``git tag``

- View details of a tag:

  ``git show <tag-name>``

- Create a tag for a specific commit:

  ``git tag <tag-name> <commit-hash>``

- Push a tag to remote:

  ``git push origin <tag-name>``

- Push all tags:

  ``git push origin --tags``

- Delete a local tag:

  ``git tag -d <tag-name>``

- Delete a remote tag:

  ``git push origin --delete <tag-name>``

Ignoring Files
==============

- Create a ``.gitignore`` file to exclude files from tracking:

  ``echo "node_modules/" > .gitignore``

- Add patterns to ``.gitignore``:

  | ``*.log`` - ignore log files
  | ``node_modules/`` - ignore node_modules directory
  | ``.env`` - ignore environment files
  | ``*.pyc`` - ignore Python compiled files
  | ``dist/`` - ignore build directories

- Remove a file that was accidentally tracked:

  ``git rm --cached <file-name>``

- Remove a directory:

  ``git rm -r --cached <directory-name>``

Best Practices and Tips
=======================

Commit Messages
---------------

- Use clear, descriptive commit messages (50 characters or less for the subject line)
- Use imperative mood: "Add feature" instead of "Added feature"
- Separate subject and body with a blank line if adding detailed description
- Example structure:

  ::

    Add user authentication

    - Implement login form
    - Add password validation
    - Setup session management

Branch Naming Conventions
--------------------------

- Use descriptive branch names with prefixes:

  | ``feature/<feature-name>`` - for new features
  | ``fix/<issue-name>`` - for bug fixes
  | ``refactor/<feature-name>`` - for code refactoring
  | ``docs/<change>`` - for documentation updates

- Examples:

  | ``feature/user-authentication``
  | ``fix/login-bug-123``
  | ``refactor/database-queries``

General Tips
------------

- Always run ``git status`` before switching or merging branches.
- Review changes with ``git diff`` before committing.
- Use ``git log --oneline --graph --decorate --all`` to visualize branch history.
- Commit frequently with meaningful messages.
- Pull from remote before starting new work.
- Never force push to shared branches (use ``git push --force-with-lease`` if necessary).
- Keep commits focused on one logical change.

References
==========

- Git official documentation: https://git-scm.com/docs
- GitHub Help: https://docs.github.com/
- GitHub CLI: https://cli.github.com/manual/
- Pro Git Book: https://git-scm.com/book/en/v2
- Kunal Kushwaha's Git & GitHub Course: https://www.youtube.com/playlist?list=PL0lo9MOBetEFcp4SCWinBdpml9B2U25-f

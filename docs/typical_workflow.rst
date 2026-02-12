Typical Git Workflow
====================

A step-by-step guide for a typical feature development workflow: create a branch, make commits, merge locally, create a PR, and clean up.

Key Terminology
===============

Before you start, understand the difference between:

- **origin**: The remote repository on GitHub (or your Git server). It's a reference to where your repository is hosted.
- **main**: A branch name - specifically, the default/main branch in your repository. It's where stable, production-ready code lives.
- **origin main** or **origin/main**: Refers to the ``main`` branch as it exists on the remote (origin). This is different from your local ``main`` branch.

When you run ``git pull origin main``, you're fetching the latest version of the ``main`` branch from the remote (origin) and merging it into your local ``main`` branch.

Prerequisites
=============

- You are working on a repository with a main branch (e.g., ``main`` or ``master``)
- You have already cloned the repository
- You are currently on your main branch (e.g., ``main``)

Step 1: Create a New Branch
============================

Switch to your main branch first (adjust branch name as needed):

``git switch main``

Update your local main branch with the latest changes from remote:

``git pull origin main``

Create a new branch for your feature:

``git switch -c new_branch``

This creates and switches to the new branch. Replace ``new_branch`` with your branch name.

Step 2: Make Changes and Commit
================================

Edit your files as needed.

Check the status of your changes:

``git status``

Stage your changes:

``git add <file-name>``

or stage all changes:

``git add .``

Commit your changes with a message:

``git commit -m "Add feature description"``

Repeat Steps 1-2 as you make more changes. Create multiple commits as needed:

``git add <file-name>``

``git commit -m "Update feature with improvements"``

Step 3: Merge Locally (Optional but Recommended)
================================================

Before pushing to remote, merge your changes into the main branch locally to verify everything works together.

Switch back to main branch:

``git switch main``

Make sure main is up to date:

``git pull origin main``

Merge your feature branch into main:

``git merge new_branch``

If there are merge conflicts, resolve them:

1. Open the conflicted files and resolve the conflict markers
2. Stage the resolved files: ``git add <file-name>``
3. Complete the merge: ``git commit``

Step 4: Push Your Feature Branch to Remote
===========================================

Switch back to your feature branch:

``git switch new_branch``

Push your branch to remote and set upstream tracking:

``git push -u origin new_branch``

Step 5: Create a Pull Request
==============================

**Using GitHub Web UI:**

1. Go to your repository on GitHub
2. You should see a prompt to create a pull request for your recently pushed branch
3. Click "Compare & pull request"
4. Add a title and description
5. Select the base branch (e.g., ``main``) and your feature branch
6. Click "Create Pull Request"

**Using GitHub CLI:**

Create a PR interactively:

``gh pr create --base main --head new_branch``

or auto-fill from commits:

``gh pr create --fill --base main --head new_branch``

Step 6: Review and Merge PR
============================

- Request reviewers to review your PR
- Address any feedback and push additional commits to your feature branch if needed
- Once approved, merge the PR using GitHub UI or CLI

Step 7: Delete the Feature Branch Locally
==========================================

After the PR is merged on remote, delete the local branch:

``git switch main``

``git branch -d new_branch``

Step 8: Delete the Feature Branch on Remote
============================================

Delete the remote branch:

``git push origin --delete new_branch``

Step 9: Clean Up Your Local Repository
=======================================

Update your local main branch with latest changes from remote:

``git pull origin main``

You're now ready to start a new feature or bug fix!

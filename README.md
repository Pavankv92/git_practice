# Git Practice

A comprehensive Git learning repository with documentation on Git commands and workflows.

## Overview

This repository contains detailed guides and reference materials for learning Git and GitHub, based on Kunal Kushwaha's "Git & GitHub Full Course for Beginners". Whether you're a beginner or need a quick reference, you'll find everything you need here.

## Contents

### Documentation Files

- **`docs/basic_commands.rst`** - Complete reference of all fundamental Git commands
  - Installation and setup
  - Repository initialization
  - Staging and committing
  - Branching operations
  - Merging and rebasing
  - Remote repository management
  - Undoing changes
  - GitHub integration
  - Tagging and `.gitignore`
  - Best practices and tips

- **`docs/typical_workflow.rst`** - Step-by-step guide for a typical development workflow
  - Key terminology (origin vs main)
  - Creating a new branch
  - Making commits
  - Merging locally
  - Creating pull requests
  - Deleting branches
  - Complete workflow example

## Quick Start

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd git_practice
   ```

2. Review the documentation:
   - Start with `docs/typical_workflow.rst` for a practical walkthrough
   - Reference `docs/basic_commands.rst` for specific Git commands

## Typical Workflow Example

```bash
# 1. Create and switch to a new branch
git switch -c new_branch

# 2. Make changes and commit
git add .
git commit -m "Add your feature"

# 3. Push to remote
git push -u origin new_branch

# 4. Create a pull request on GitHub

# 5. After merging, clean up locally and remotely
git switch main
git branch -d new_branch
git push origin --delete new_branch
```

## Key Concepts

- **origin**: Your remote repository (on GitHub or another Git server)
- **main**: Your default/main branch - where stable code lives
- **Branch**: A separate line of development for features or fixes
- **Commit**: A snapshot of your changes with a descriptive message
- **Pull Request**: A way to propose changes and discuss them before merging

## Learning Resources

- [Official Git Documentation](https://git-scm.com/docs)
- [GitHub Help](https://docs.github.com/)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [GitHub CLI](https://cli.github.com/manual/)

## Notes

- This repository is configured to ignore `.DS_Store` files (macOS system files)
- All documentation uses `main` as the default branch name, but adjust as needed for your repository
- Commands are written for modern Git versions with `git switch` and `git restore`; older commands are noted where applicable

## License

This is a learning repository for educational purposes.

# Git Essentials

## Purpose

Track file changes and manage version history.

Git is a version control system.
GitHub is a platform for hosting Git repositories.

## Initial Configuration

git config --global user.name "Nicholas Goh"
git config --global user.email "your-email"

git config --list

--global : Apply settings to current OS user
--local : Apply settings to current repository

## Common Commands

git init : Initialise repository
git clone : Clone existing repository
git status : Display repository status
git add : Stage changes
git commit : Record staged changes
git push : Upload commits
git pull : Fetch and integrate changes
git fetch : Retrieve remote changes
git log : Display commit history
git diff : Compare changes
git remote : Manage remote connections

## Common Flags

-m : Specify commit message
-u : Set upstream when pushing
-v : Verbose output
--oneline : Compact commit history
--all : Include all references where supported

## New Local Repository

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin REPOSITORY_URL
git push -u origin main

## Existing GitHub Repository

git clone REPOSITORY_URL

Enter the cloned repository before editing.

git status
git add .
git commit -m "docs: update Linux notes"
git push

## Branch Management

git branch
git switch -c feature
git switch main
git merge feature

## Useful Commands

git remote -v
git log --oneline
git diff
git diff --staged
git fetch origin
git pull origin main

## Important Concepts

Working directory:
Files currently being edited.

Staging area:
Changes selected for the next commit.

Local repository:
Commit history stored on your machine.

Remote repository:
Repository hosted on another system.

## Important Notes

git add . stages changes under the current path.

Committing does not upload changes to GitHub.

Git push uploads local commits.

Git clone normally configures origin automatically.

Git fetch does not integrate changes into
the current working branch.

Git configuration identifies the commit author,
not the GitHub authentication account.

Never commit passwords, private keys or API keys.

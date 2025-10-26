# Essential Git Commands Cheatsheet

This document provides a summary of common Git commands for repository setup, daily workflows, branching, and fixing mistakes.

## 1. Initial Configuration & Setup

*   **Configure Your Identity (Global):**
    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    ```

*   **Initialize a Repository:**
    ```bash
    # In an existing project directory
    git init -b main
    ```

*   **Clone an Existing Repository:**
    ```bash
    git clone <repository_url>
    ```

*   **Connect to a Remote Repository:**
    ```bash
    git remote add origin <repository_url>
    ```

*   **Change a Remote's URL:**
    ```bash
    git remote set-url origin <new_repository_url>
    ```

## 2. Core Workflow (Daily Commands)

*   **Stage Files for Commit:**
    ```bash
    # Stage a specific file
    git add <file_name>

    # Stage all new and modified files
    git add .
    ```

*   **Commit Staged Files:**
    ```bash
    git commit -m "Your descriptive commit message"
    ```

*   **Push Commits to Remote:**
    ```bash
    # Push the current branch to its upstream remote (after the first push)
    git push

    # First time pushing a new branch (establishes tracking)
    git push -u origin <branch_name>
    ```

*   **Fetch and Merge Remote Changes:**
    ```bash
    # Fetch and merge changes from the remote tracking branch
    git pull

    # Be explicit about which branch to pull from
    git pull origin <branch_name>
    ```

## 3. Branching & Merging

*   **List Branches:**
    ```bash
    # List all local branches
    git branch

    # List all remote branches
    git branch -r
    ```

*   **Create a New Branch:**
    ```bash
    git branch <new_branch_name>
    ```

*   **Switch to a Branch:**
    ```bash
    git checkout <branch_name>
    ```

*   **Create and Switch to a New Branch:**
    ```bash
    git checkout -b <new_branch_name>
    ```

*   **Merge Changes:**
    ```bash
    # Merges <branch_name> into your CURRENT branch
    git merge <branch_name>
    ```

*   **Rebase Branch:**
    ```bash
    # Re-applies commits from your CURRENT branch on top of <branch_name>
    git rebase <branch_name>
    ```

*   **Delete a Local Branch:**
    ```bash
    # Safe delete (only works if merged)
    git branch -d <branch_name>

    # Force delete (discards all work)
    git branch -D <branch_name>
    ```

*   **Delete a Remote Branch:**
    ```bash
    git push origin --delete <branch_name>
    ```

## 4. Undoing Changes

*   **Undo Local Commits (Rewrites History):**
    ```bash
    # Undoes the last commit but keeps changes in the staging area
    git reset --soft HEAD~1

    # Undoes the last commit but keeps changes as unstaged files
    git reset --mixed HEAD~1

    # COMPLETELY DESTROYS the last commit and all associated work
    git reset --hard HEAD~1
    ```

*   **Undo a Pushed Commit (Safe for Shared History):**
    ```bash
    # Creates a new commit that is the inverse of the specified commit
    git revert <commit_hash>
    ```

*   **Squash Commits:**
    ```bash
    # Interactively combine the last N commits into one
    git rebase -i HEAD~<N>
    ```

## 5. Inspecting the Repository

*   **Check Repository Status:**
    ```bash
    git status
    ```

*   **View Commit History:**
    ```bash
    # Full, detailed log
    git log

    # Concise, one-line log
    git log --oneline
    ```

*   **View Configured Remotes:**
    ```bash
    git remote -v
    ```

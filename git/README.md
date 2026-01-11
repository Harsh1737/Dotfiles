# Git congif files
Git configuration is layered.

## Order of precedence ===
git config --list --show-origin

1. System configuration
			/etc/gitconfig or /usr/local/etc/gitconfig
			All users, all repos
			git config --system --list

2. Global (user) configuration
			~/.gitconfig
			One user, all repos
			git config --global --list

3. Local (repo) configuration
			.git/config

4. Worktree configuration
			.git/config.Worktree
			One Worktree (Same repo, multiple working dirs)
			git Worktree

5. Command-line options

6. Env vars

# [credential "https://atc-github.azure.cloud.bmw"]
	provider = github
What provider = github really means

This tells Git (via Git Credential Manager):

“Treat this server as a GitHub-compatible authentication system”

Practically, this means:

OAuth-based login
Personal Access Tokens (PATs)
GitHub Enterprise SSO
Browser-based login flows

Even though the hostname is custom, it behaves like GitHub Enterprise.
Remote URL starts with         | Provider used | Typical auth            |
| ---------------------------- | ------------- | ----------------------- |
| atc-github.azure.cloud.bmw   | github        | GitHub Enterprise SSO   |
| dev.azure.com                | azure         | Azure DevOps OAuth      |
| github.com                   | github        | Public GitHub PAT/OAuth |


# With SSH vs HTTPS (common confusion)

These credential blocks apply only to HTTPS.

This will NOT use them:
git@atc-github.azure.cloud.bmw:org/repo.git


SSH uses:
			~/.ssh/config
			SSH keys


# MERGE vs REBASE

🧠 When to Use What
Use merge when:

Working on main / develop
Collaborating with others
You want full history preserved

Use rebase when:

Updating your local feature branch
Cleaning up commits before PR
You want a tidy commit history

🔥 Common Real-World Workflow
# Update feature branch safely
git checkout feature
git fetch origin
git rebase origin/main


Then later:

git checkout main
git merge feature
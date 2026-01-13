# Claude Code Skills

This repository contains custom skills for Claude Code CLI.

## Skills

### jira-create

Create Jira tickets (issues, epics, tasks) using the Jira REST API.

**Setup:**

Add the following environment variables to your `~/.zshrc` or `~/.bashrc`:

```bash
export JIRA_API_TOKEN="<your-jira-api-token>"
export JIRA_EMAIL="<your-email@example.com>"
export JIRA_SERVER="<https://your-domain.atlassian.net>"
export JIRA_PROJECT="<YOUR-PROJECT-KEY>"
```

**Usage:**

The skill provides commands to create different types of Jira issues including epics, stories, bugs, and more.

See [jira-create/SKILL.md](jira-create/SKILL.md) for detailed documentation.

## Installation

1. Clone this repository to your Claude skills directory:
   ```bash
   cd ~/.claude/skills
   git clone https://github.com/dvillarama/claude-skills.git .
   ```

2. Configure the required environment variables for each skill

3. Restart your shell or run `source ~/.zshrc` to load the environment variables

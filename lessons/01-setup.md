# Lesson 01: Setting Up Claude Code

## Overview

This lesson walks you through installing and configuring Claude Code — Anthropic's official CLI for Claude — so you can start using AI-assisted development workflows.

## Prerequisites

- A terminal / command-line interface (Terminal on macOS/Linux, PowerShell or WSL on Windows)
- [Node.js](https://nodejs.org/) version 18 or higher
- An [Anthropic API key](https://console.anthropic.com/)

---

## Step 1: Install Claude Code

Claude Code is distributed as an npm package. Install it globally:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify the installation:

```bash
claude --version
```

You should see a version number printed, e.g. `1.x.x`.

---

## Step 2: Authenticate

Claude Code needs your Anthropic API key to make requests on your behalf.

```bash
claude
```

On first run, Claude Code will prompt you to log in or paste your API key. Follow the on-screen instructions.

Alternatively, you can set the key as an environment variable:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

Add this line to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.) to make it permanent.

---

## Step 3: Open a Project

Navigate to any code repository (or create a new folder):

```bash
mkdir my-first-project && cd my-first-project
git init
claude
```

Claude Code launches an interactive session scoped to your current directory. It can read files, run commands, and help you build features — all from the terminal.

---

## Step 4: Try Your First Prompt

Once inside the Claude Code session, try:

```
Create a README.md that describes this project.
```

Claude will generate the file and ask for your approval before writing it.

---

## Key Concepts for PMs

| Concept | What it means |
|---|---|
| **Session** | One conversation with Claude Code in a directory |
| **Tools** | Actions Claude can take: read files, run tests, edit code |
| **Permissions** | You approve or deny each tool call |
| **CLAUDE.md** | A project-level instruction file Claude reads on startup |

---

## Next Steps

- [Lesson 02: Your First Feature Request →](./02-first-feature.md)
- Read the [official Claude Code docs](https://docs.anthropic.com/en/docs/claude-code/overview)

---

## Troubleshooting

**`claude: command not found`**
Make sure your npm global bin directory is on your `PATH`. Run `npm bin -g` to find it and add it to your shell profile.

**API key errors**
Double-check that your key starts with `sk-ant-` and has not expired. Generate a new one at [console.anthropic.com](https://console.anthropic.com/).

# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Purpose

This repository is a personal library of custom Claude Code slash commands. Each command lives in its own folder and is defined as a single Markdown file.

## Repository Structure

```
<command-name>/
    <command-name>.md   ← command definition (frontmatter + instructions)
_template/
    template.md         ← skeleton to copy when creating a new command
```

## Command Format

Commands are Markdown files with YAML frontmatter. Key frontmatter fields:

```yaml
---
description: Shown in the /help list
argument-hint: [optional-argument]   # displayed as usage hint
allowed-tools: Bash                  # tools the command may invoke
---
```

Use `$ARGUMENTS` inside the body to access whatever the user passes after the command name.

## Adding a New Command

1. Copy `_template/template.md` into a new folder: `<command-name>/<command-name>.md`
2. Fill in frontmatter and replace the placeholder sections.
3. To use the command locally, symlink or copy the file to `~/.claude/commands/<command-name>.md`.

## Available Commands

| Command | Scope arg | Description |
|---|---|---|
| `/commit-message [scope]` | optional | Generates a Conventional Commits message from staged changes |

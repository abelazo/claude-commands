---
description: Generate a Conventional Commits message from staged changes
argument-hint: [scope]
allowed-tools: Bash
---

Generate a git commit message following the [Conventional Commits specification](https://www.conventionalcommits.org/) based on the currently staged changes.

<instructions>
1. Run `git diff --staged` to inspect all staged changes.
2. Determine the appropriate commit type:
   - `feat`: introduces a new feature
   - `fix`: patches a bug
   - `docs`: documentation changes only
   - `style`: formatting, whitespace — no logic change
   - `refactor`: code restructuring without feature or bug change
   - `test`: adding or correcting tests
   - `chore`: build process, tooling, or dependency updates
3. Write a short, imperative-mood description (max 72 characters for the full header line).
4. Scope handling:
   - $1 contains the `scope` of the commit (e.g., a JIRA ticket or module name).
   - If `scope` is non-empty, use it as the scope: `type(scope): description`
   - If `scope` is empty, omit the scope: `type: description`
5. If there are breaking changes, append `!` after the type/scope and add a `BREAKING CHANGE:` footer.
</instructions>

Always start `description` with uppercase.

Output ONLY the commit message. Do NOT add explanations, markdown formatting, steps outputs, github outputs or code fences around it.

<examples>
    <example>
        docs(JIRA-1234): Add just documentation to README.md
    </example>
    <example>
        feat: First version of new StealMoney endpoint
    </example>
</examples>

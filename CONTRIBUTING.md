# Contributing

Thank you for helping keep this catalog accurate. You can [suggest a tool](../../issues/new) without editing anything, or open a pull request.

## What belongs here

A project qualifies when all of the following are true:

- It is a public GitHub repository that extends, configures, connects or orchestrates AI coding agents.
- Its README explains what it does and how to install it.
- It does something useful beyond a single generic prompt.
- It is not already listed, including under a former repository name.

Star count is not a requirement. Small, well-documented projects are welcome.

Projects that are archived, unmaintained or inactive are accepted only when they are still useful or are the main option for an agent. They must carry a status tag.

## Entry format

Each entry is one line:

```markdown
- **[Project Name](https://github.com/owner/repo)** — Short factual description. `Stars: 1.2k` · `Type: Skill` · `Agents: Claude Code, OpenCode`
```

Optional tags follow at the end, in this order:

```markdown
- **[Project Name](https://github.com/owner/repo)** — Short factual description. `Stars: 1.2k` · `Type: Skill` · `Agents: Codex` · `Official` · `Archived`
```

| Field | Rule |
| --- | --- |
| Name and URL | Use the current repository URL, not a redirect from an old name. |
| Description | English, factual, one or two short sentences, ending with a period. No marketing claims. |
| `Stars` | The rounded number on the day you add the entry. Omit the field if you cannot check it. |
| `Type` | One value from the list below. |
| `Agents` | Only agents named in the project's own documentation, separated by commas. |
| `Official` | Only if the owner of the agent, protocol or integrated service publishes the project. Anything without this tag is a community project. |
| `Archived` | The repository is archived on GitHub. |
| `Unmaintained` | The project says it is deprecated, retired or no longer maintained. |
| `Inactive` | The repository has had no push for more than 12 months. |

Use at most one status tag. If several apply, use the first one that fits in the order of the table.

### Types

`Skill`, `Plugin`, `MCP Server`, `Extension`, `Hook`, `Command`, `Rules`, `Agent`, `Mode`, `Workflow`, `Tool`, `Framework`, `Prompt`, `Integration`, `Directory`, `Protocol`.

Choose the type that matches how the project is delivered:

- `Skill` means the project ships `SKILL.md` files. An MCP server is not a skill.
- `Plugin` means the project installs through an agent's plugin system.
- `Directory` means a list or marketplace that points to other projects.

### Agents

`Claude Code`, `Codex`, `OpenCode`, `Cursor`, `Windsurf`, `Gemini CLI`, `Cline`, `Roo Code`, `Aider`, `Continue`, `GitHub Copilot`, `Zed`, `Antigravity`.

Use `Any MCP client`, `Any ACP client` or `Agent-agnostic` when the project is not tied to named agents.

## Where to put an entry

1. If the project targets one agent, use that agent's section.
2. If it supports several agents equally, use **Universal Resources** and list the agents in the entry.
3. List each project once. If it fits two sections, choose the closer one.
4. Keep entries in alphabetical order by name within a section.

If you add the first entry to a section that holds only an explanatory note, replace the note.

## Reporting problems

Open an issue if a link is dead, a project was renamed or archived, or a compatibility claim is wrong. Include a link that shows the current state.

## Conduct and licensing

- Disclose your relationship to a project you submit.
- Write your own description. Do not paste text from the project's README.
- Contributions to this catalog are released under the [MIT License](LICENSE). Listed projects keep their own licenses.

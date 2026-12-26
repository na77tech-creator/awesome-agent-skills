# Research Notes

This file records how the catalog was built. All numbers describe the state on December 26, 2026.

## Results

| Step | Count |
| --- | --- |
| GitHub search queries | 56 |
| Web search queries | 19 |
| Existing lists and directories that yielded links | 25 |
| Unique repositories returned by GitHub search | 3,707 |
| Unique repositories found through search, lists and manual seeds | 12,340 |
| Repositories whose README was fetched and screened | 569 |
| Repositories shortlisted for detailed review | 415 |
| Shortlisted, then excluded because they are archived | 10 |
| Shortlisted, then cut to keep the catalog focused | 115 |
| **Listed in the README** | **290** |

Of the 290 listed projects, 84 are official and 206 are community projects.

## How Projects Were Verified

For each listed project:

1. GitHub's API confirmed that the repository exists and returned its current name, stars, last push, archive state and fork state.
2. The README was fetched. Its opening section was read, a script located the passages that name each agent, and weak matches were reviewed by hand. Long READMEs were not read from beginning to end.
3. The description was written from the README and compared with the repository's own GitHub description.
4. Agents were listed only when the project's documentation names them as supported.
5. Renamed repositories were resolved to their current URL, and duplicates were removed by URL.
6. The final URL was requested over HTTPS and had to return status 200 without a redirect.

## Sources

### Web Pages

- [Windsurf is now Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop)
- [Cursor is now Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
- [Grok Build rules documentation](https://docs.grok.com/build/agents-window/rules)
- [Cline is joining Replit](https://docs.cline.bot/joining-replit)
- [Roo Code documentation with the shutdown notice](https://roocodeinc.github.io/Roo-Code/)
- [Continue README](https://github.com/continuedev/continue#readme)
- [Gemini CLI README](https://github.com/google-gemini/gemini-cli#readme)

Documentation for OpenCode, Zed, GitHub Copilot, Codex and Claude Code was also consulted.

### Lists and Directories

These were used to find candidates. A project was never accepted only because a list includes it.

- `hesreallyhim/awesome-claude-code`
- `jqueryscript/awesome-claude-code`
- `rohitg00/awesome-claude-code-toolkit`
- `VoltAgent/awesome-agent-skills`
- `ComposioHQ/awesome-codex-skills`
- `RoggeOhta/awesome-codex-cli`
- `hashgraph-online/awesome-codex-plugins`
- `awesome-opencode/awesome-opencode`
- `PatrickJS/awesome-cursorrules`
- `ichoosetoaccept/awesome-windsurf`
- `Piebald-AI/awesome-gemini-cli`
- `Piebald-AI/awesome-gemini-cli-extensions`
- `github/awesome-copilot`
- `cline/mcp-marketplace`
- `punkpeye/awesome-mcp-servers`
- `travisvn/awesome-claude-skills`
- `ComposioHQ/awesome-claude-skills`
- `bradAGI/awesome-cli-coding-agents`
- `sanjeed5/awesome-cursor-rules-mdc`
- `RooCodeInc/Roo-Code`
- `cursor/community-plugins`
- `jtgsystems/Custom-Modes-Roo-Code`
- `alarno/RooFlow`
- `heilcheng/awesome-agent-skills`
- `skillmatic-ai/awesome-agent-skills`

## Search Queries

### GitHub Repository Search

The number is the total that GitHub reported. Anonymous search was sorted by stars, and only the first 100 results of each query were collected.

| Query | Matches |
| --- | ---: |
| `topic:claude-code` | 165,524 |
| `topic:claude-skills` | 25,350 |
| `topic:claude-code-skills` | 4,118 |
| `topic:claude-code-plugin` | 23,135 |
| `topic:claude-code-plugins` | 1,390 |
| `topic:claude-code-hooks` | 1,439 |
| `topic:claude-code-commands` | 82 |
| `topic:claude-code-subagents` | 154 |
| `topic:agent-skills` | 70,449 |
| `topic:codex-skills` | 4,422 |
| `topic:codex-plugin` | 2,774 |
| `topic:codex-cli` | 4,623 |
| `topic:opencode` | 17,149 |
| `topic:opencode-plugin` | 2,816 |
| `topic:opencode-skills` | 329 |
| `topic:cursor-rules` | 929 |
| `topic:windsurf` | 2,088 |
| `windsurf rules in:name,description` | 354 |
| `topic:gemini-cli` | 7,103 |
| `topic:gemini-cli-extension` | 5,723 |
| `org:gemini-cli-extensions` | 45 |
| `topic:cline` | 1,328 |
| `topic:clinerules` | 6 |
| `cline rules in:name,description` | 158 |
| `topic:roo-code` | 125 |
| `topic:aider` | 650 |
| `aider conventions in:name,description` | 8 |
| `aider in:name neovim OR emacs OR vscode` | 1,952 |
| `topic:continue-dev` | 60 |
| `continue.dev in:name,description` | 458 |
| `org:continuedev` | 10 |
| `topic:github-copilot` | 5,983 |
| `topic:copilot-instructions` | 149 |
| `topic:copilot-extension` | 43 |
| `copilot agents in:name` | 531 |
| `topic:zed-extension mcp` | 46 |
| `zed mcp in:name,description` | 444 |
| `zed agent in:name,description extension` | 47 |
| `topic:mcp-server stars:>1500` | 284 |
| `topic:mcp stars:>3000` | 478 |
| `topic:agents-md` | 4,316 |
| `topic:agent-client-protocol` | 1,034 |
| `topic:subagents` | 2,746 |
| `topic:spec-driven-development` | 4,008 |
| `topic:vibe-coding stars:>500` | 165 |
| `topic:coding-agents` | 14,830 |
| `git worktree agents parallel in:description stars:>200` | 16 |
| `system prompts coding in:name,description stars:>1000` | 9 |
| `org:modelcontextprotocol` | 49 |
| `org:anthropics` | 100 |
| `copilot chat neovim OR emacs in:name,description` | 3,027 |
| `org:zed-industries mcp OR agent OR acp OR claude OR codex` | 3 |
| `opencode in:name plugin in:description` | 7,616 |
| `org:github mcp OR copilot OR spec OR agent` | 43 |
| `org:microsoft mcp OR copilot OR skills` | 427 |
| `roo modes in:name,description` | 382 |

### Web Search

- best Claude Code skills plugins hooks collection GitHub 2026
- OpenAI Codex skills repository plugins subagents GitHub awesome codex
- OpenCode plugins ecosystem list GitHub opencode.ai docs ecosystem
- Windsurf rules workflows community GitHub repository Cascade workflows collection
- Zed editor AI MCP server extension GitHub context server extensions rules library
- aider conventions repository aider integrations neovim emacs vscode plugin GitHub
- Continue.dev rules GitHub awesome-rules continue extension config MCP blocks
- Roo Code custom modes GitHub collection roomodes memory bank status 2026
- Gemini CLI extensions gallery GitHub best community extensions skills
- Windsurf rebrand Devin Desktop Cognition 2026 rules workflows Cascade still supported
- Gemini CLI Antigravity CLI transition 2026 extensions support announcement
- Roo Code shutdown OR sunset OR archived 2026 extension announcement successor
- GitHub Copilot custom agents instructions skills collection repository awesome-copilot coding agent MCP
- Cursor plugins marketplace GitHub repository cursor rules mdc collection community workflows
- Cline MCP marketplace GitHub cline hooks skills clinerules prompts repository
- aider no longer maintained 2026 fork successor cecli aider-ce
- docs.devin.ai desktop Cascade end of life rules workflows skills Devin Local .windsurf/rules supported
- Cursor Continue.dev acquisition 2026 announcement Continue joins Cursor
- Cursor renamed Grok Build xAI SpaceX Cursor desktop app December 2026

## Excluded Projects

### Archived, Retired or Replaced

| Project | Reason |
| --- | --- |
| `gsd-build/get-shit-done` | Continued as `open-gsd/gsd-core`, which is listed. |
| `stravu/crystal` | Replaced by Nimbalyst, according to its own description. |
| `gemini-cli-extensions/firebase` | Deprecated in favor of `firebase/agent-skills`, which is listed. |
| `anthropics/claude-plugins-community` | Deprecated. Its README says the repository will be archived and deleted. |
| `semgrep/mcp`, `dagger/container-use`, `coder/agentapi`, `microsoft/autogen`, `browserbase/mcp-server-browserbase`, `docker/mcp-gateway` | Archived on GitHub. |
| `Pleaseprompto/notebooklm-skill`, `iannuttall/claude-agents`, `steipete/agent-rules`, `wshobson/commands` | Archived on GitHub. |
| `malhashemi/opencode-skills`, `zenobi-us/opencode-skillful`, `kdcokenny/opencode-worktree`, `kdcokenny/opencode-workspace`, `kdcokenny/opencode-background-agents` | Archived on GitHub. |
| `joshuavial/aider.nvim`, `GeorgesAlkhouri/nvim-aider`, `lee88688/aider-composer`, `Exafunction/codeium.el` | Archived on GitHub. |
| `continuedev/instinct`, `noesamaille/continue-watsonx`, `jezweb/roo-commander`, `github/copilot-plugins` | Archived on GitHub. |
| OpenCode goal plugins | OpenCode now has the feature built in. |

### Safety and Policy

| Project | Reason |
| --- | --- |
| Subscription and credential bridges, such as `opencode-claude-auth`, `opencode-openai-codex-auth`, `opencode-gemini-auth` and `copilot-api` | They reuse subscription credentials outside the vendor's own client. This catalog does not list them because that can conflict with the vendor's terms. |
| Account switchers and resellers | Same reason. |
| `raniaalmeida54/windsurf-rules`, `newshellowl9899/copilot-instructions` | Near-identical template pages with almost the same star count. Not verified and not listed. |

### Not Found

These names appear in other lists or articles but returned 404: `continuedev/rules`, `continuedev/awesome-rules`, `SchneiderSam/awesome-windsurfrules`, `Mnehmos/rooroo`, `bmadcode/cursor-custom-agents-rules-generator`, `tuannvm/codex-mcp-server`.

### Cut for Focus

The projects below were shortlisted. They were left out because a listed project covers the same need, because their scope is narrow, or to keep sections short. They are candidates for later additions. Users of `agentdeskai/browser-tools-mcp` should note that its README reports critical vulnerabilities in the unsupported 1.x versions, fixed in 2.0.

<details>
<summary>Show 115 repositories</summary>

- `aannoo/hcom`
- `addyosmani/gemini-cli-tips`
- `agent-of-empires/agent-of-empires`
- `agentdeskai/browser-tools-mcp`
- `agnusdei1207/opencode-orchestrator`
- `aider-ai/grep-ast`
- `alicodex/cline-rules-nextjs-template`
- `andreaswasita/copilot-agents-dojo`
- `angristan/opencode-wakatime`
- `apify/agent-skills`
- `arabold/docs-mcp-server`
- `asheshgoplani/agent-deck`
- `ast-grep/ast-grep-mcp`
- `astronomer/agents`
- `austenstone/copilot-cli`
- `avdlee/swift-concurrency-agent-skill`
- `batrachianai/toad`
- `blader/humanizer`
- `bradagi/awesome-cli-coding-agents`
- `ccplugins/awesome-claude-code-plugins`
- `cedarscript/cedarscript-integration-aider`
- `centminmod/my-claude-code-setup`
- `chriswiles/claude-code-showcase`
- `cluster444/agentic`
- `codegraphcontext/codegraphcontext`
- `conorluddy/ios-simulator-skill`
- `contains-studio/agents`
- `continuedev/checks`
- `coreyhaines31/marketingskills`
- `davepoon/buildwithclaude`
- `daymade/claude-code-skills`
- `derekbar90/opencode-conductor`
- `dicklesworthstone/destructive_command_guard`
- `diet103/claude-code-infrastructure-showcase`
- `different-ai/opencode-browser`
- `different-ai/openwork`
- `doobidoo/mcp-memory-service`
- `dpearson2699/swift-ios-skills`
- `enescingoz/roo-advanced-memory-bank`
- `feiskyer/codex-settings`
- `firecrawl/opencode-firecrawl`
- `folke/sidekick.nvim`
- `frankbria/ralph-claude-code`
- `franlol/opencode-md-table-formatter`
- `g36maid/zed-mcp-server-markitdown`
- `gastownhall/gastown`
- `gemini-cli-extensions/flutter`
- `gemini-cli-extensions/genkit`
- `gentleman-programming/gentle-ai`
- `getsentry/skills`
- `ghoulr/opencode-websearch-cited`
- `github/copilot-cli-for-beginners`
- `glittercowboy/taches-cc-resources`
- `gmickel/flow-next`
- `goldziher/ai-rulez`
- `graphify-labs/graphify`
- `greatscottymac/context-portal`
- `greggh/claude-code.nvim`
- `haleclipse/ccometixline`
- `hosenur/portal`
- `jaktestowac/awesome-copilot-for-testers`
- `jeremylongshore/tons-of-skills-marketplace`
- `jwadow/agentic-prompts`
- `kleosr/cursorkleosr`
- `lackeyjb/playwright-skill`
- `langchain-ai/deepagents`
- `leonxlnx/taste-skill`
- `ljagiello/ctf-skills`
- `loamstudios/zed-mcp-server-linear`
- `loamstudios/zed-mcp-server-sequential-thinking`
- `lst97/claude-code-sub-agents`
- `lutzleonhardt/mcpm-aider`
- `marcinjahn/gemini-cli.nvim`
- `matlab/matlab-agentic-toolkit`
- `mco-org/mco`
- `microsoft/mcp`
- `microsoft/skills`
- `mongodb-js/mongodb-mcp-server`
- `mruprizing/zed-mcp-server-shadcn`
- `mtymek/opencode-obsidian`
- `neondatabase/mcp-server-neon`
- `obra/episodic-memory`
- `obra/superpowers-marketplace`
- `obsidianmd/obsidian-skills`
- `parcadei/continuous-claude-v3`
- `peonping/peon-ping`
- `perrypixel/10x-tool-calls`
- `pimzino/claude-code-spec-workflow`
- `qdrant/mcp-server-qdrant`
- `raine/workmux`
- `rait-09/obsidian-agent-client`
- `ravitemer/mcphub.nvim`
- `ruvnet/ruv-dev`
- `sawyerhood/dev-browser`
- `secondsky/claude-skills`
- `sellisd/roomodes`
- `semgrep/skills`
- `sengokudaikon/aider-mcp-server`
- `shanraisshan/claude-code-hooks`
- `stevemolitor/claude-code.el`
- `stolinski/opencode-sentry-monitor`
- `strands-agents/harness-sdk`
- `supabase-community/opencode-supabase`
- `superclaude-org/supergemini_framework`
- `tavily-ai/tavily-mcp`
- `taylorwilsdon/google_workspace_mcp`
- `timescale/pg-aiguide`
- `tirth8205/code-review-graph`
- `tninja/aider.el`
- `travisvn/awesome-claude-skills`
- `twostraws/swiftui-agent-skill`
- `vshulcz/deja-vu`
- `vtemian/octto`
- `weisser-dev/awesome-opencode`
- `xingkongliang/skills-manager`

</details>

## Under-Represented Categories

| Category | Entries | Explanation |
| --- | ---: | --- |
| Windsurf MCP Servers | 0 | Windsurf uses general MCP servers. No dedicated project passed. |
| Gemini CLI Skills | 0 | Skill collections usually support several agents and are listed under Universal Skills. |
| Zed Rules | 0 | Zed reads shared instruction files, so few Zed-only collections exist. |
| Windsurf Workflows | 1 | Little public material, and the product was renamed. |
| Claude Code MCP Servers | 1 | Most servers work with any MCP client and are listed under Universal MCP Servers. |
| Claude Code Subagents | 1 | Many collections overlap. One large collection is listed. |
| Codex Agents | 1 | Few collections made only for Codex. |
| OpenCode MCP Servers | 1 | OpenCode uses general MCP servers. |
| Cursor MCP Servers | 1 | Cursor uses general MCP servers. |
| Aider Conventions | 2 | Few maintained collections. |
| Continue Extensions | 1 | The product is read-only and has a small ecosystem. |
| Continue Rules | 1 | The product is read-only and has a small ecosystem. |

## Known Limitations

- Listed projects were not installed, run or audited. Compatibility comes from their documentation.
- Star counts are a snapshot and will become outdated. Star counts can also be manipulated, so they were not used as proof of quality.
- Search results are capped at 100 per query and sorted by stars, so new and small projects can be missing.
- `Inactive` is based on the last push to any branch. A finished tool can be inactive and still work.
- Several products changed names or owners in 2026. Projects may still use the old names in their documentation.
- The choice among similar projects is editorial.

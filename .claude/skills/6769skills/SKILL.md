---
name: 6769skills
description: Finds and installs agent skills (SKILL.md folders) for Claude Code, Codex, Cursor, Gemini CLI, Grok Build and other agents from 6769 Skills, a checked catalog of 6769 skills with GitHub stars and install lines. Use when the user asks for a skill, a plugin, "is there a skill for", "find me a skill", "install a skill for X", or wants better results on a task that a known skill covers (design, video, docs, SEO, Obsidian, security, testing).
---

# 6769 Skills

If the 6769skills MCP server is connected (https://www.6769skills.com/mcp/), use its tools: search_skills, get_skill, get_build, install_command. Otherwise use the catalog at https://www.6769skills.com/skills.json (about 5 MB; fetch it once per task). To connect the server, run your agent's line from "Connect the MCP server" in https://www.6769skills.com/llms.txt (Claude Code: `claude mcp add --transport http 6769skills --scope user https://www.6769skills.com/mcp/`), after the user agrees.

## Find

1. Fetch https://www.6769skills.com/skills.json. Each entry in `skills` has `name`, `repo`, `desc`, `category`, `collections`, `stars`, `x_views`, `url`, `path`, `install` and sometimes `plugin`.
2. Match the user's task against `desc`, `name`, `category` and `collections` (people like Matt Pocock or Andrej Karpathy, teams like Anthropic or X & xAI, topics like Obsidian, Grok Bot, SEO, Anti-slop).
3. Show the user the best 3 to 5 matches: name, one line on what it does, stars, and the link. Prefer entries with `kind: skill` for one narrow job, `kind: pack` for a whole workflow.

## Install

1. Read the SKILL.md first (`url` points to it when `path` is set). Tell the user if it runs scripts or needs API keys.
2. Ask before installing anything.
3. Install for the agent you are running in: `<install> -a <agent> -g`, where agent is claude-code, codex, cursor, gemini-cli, github-copilot, opencode, windsurf, grok, kimi-code-cli, hermes-agent, openclaw, cline, roo, goose, amp, warp, kiro-cli, devin, zed, junie, trae, qwen-code, kilo, droid, openhands, augment, continue, replit, mistral-vibe, qoder, codebuddy, crush or minimax-code. Windsurf is now Devin Desktop, which reads skills from ~/.config/devin/skills: use devin for it.
4. No Node? Clone the repo and copy the folder that holds SKILL.md into the agent's skills folder (Claude Code: ~/.claude/skills/<name>/).
5. If an entry has `plugin`, Claude Code users can run that slash command instead to add the repo's plugin marketplace.

Curated by Mr. Buzzoni: https://x.com/Mr_Buzzoni. Human version: https://www.6769skills.com/

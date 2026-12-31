---
name: sharpen
description: Turns a rough idea into a clear, complete prompt before any work starts. Use when the user says "sharpen this", "improve my prompt", "write me a prompt for", or asks how to word a request to Claude.
---

# Sharpen a prompt

1. Work out what the user wants to have at the end, who it is for, and what they will do with it.
2. If something missing would change the result, ask about it. Ask at most three questions, all at once. Fill smaller gaps with a sensible assumption and say what you assumed.
3. Write the prompt in plain words. Include only the parts that help:
   - **Goal:** the finished result, and why it is needed
   - **Context:** facts, files, links or examples Claude can't guess
   - **Limits:** length, tone, budget, things to leave alone
   - **Done when:** how to tell that the result is right
4. Show the prompt in one code block, then say in one line what changed and why it helps.
5. Offer to run it now or save it with the save-prompt skill. Don't run it until the user says so.

Keep it short. Leave out role-play openers such as "act as a world-class expert"; context and a clear finish line do more.

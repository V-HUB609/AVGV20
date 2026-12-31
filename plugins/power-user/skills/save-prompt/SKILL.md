---
name: save-prompt
description: Saves a prompt to the user's Google Sheet prompt library, or finds and reuses one already there. Use when the user says "save this prompt", "add this to my library", "find my prompt for", or "use my saved prompt".
---

# Prompt library

The library is the Google Sheet titled "Claude command center", tab "Prompts". Find it by title with the Google Drive connector. If the connector is off, ask the user to turn it on. If no Sheet has that title, offer to create one. If several do, ask which to use.

Read the header row first and match columns by name: Name, Category, Prompt, Skill to use, Times used, Last used, Notes.

## Save

1. Replace details that change each time with [square brackets], such as [customer name].
2. Never save passwords, API keys, account numbers or private details about other people. Remove them and tell the user.
3. If a similar prompt exists, show it and ask whether to update it or add a new one.
4. Add one row below the last filled row: a short name, a category already in use where one fits, the prompt, and Times used 0. Read the row back to check it.

## Reuse

1. Find the closest match by name, category or wording. If several fit, list them and ask.
2. Fill the brackets from the conversation and ask for anything missing.
3. Run the prompt, then add 1 to Times used and set Last used to today.
4. When Times used reaches 3, suggest turning the prompt into a skill.

# SpecStory quick guide

SpecStory is a VS Code extension that automatically saves your Copilot conversations. This guide covers the essentials.

## What SpecStory does

Every time you chat with Copilot, SpecStory saves the conversation as a Markdown file in your project. This creates a searchable history of everything you discussed with the AI.

## Why this matters

- **Review later**: Go back and re-read explanations Copilot gave you
- **Learn from patterns**: See what prompts worked well
- **Write reflections**: Use your history to complete the AI collaboration summary

## Where conversations are saved

SpecStory creates a hidden folder in your project:

```
your-project/
├── .specstory/
│   └── history/
│       ├── 2026-01-22_09-15-chat.md
│       ├── 2026-01-22_10-30-chat.md
│       └── ...
```

Each file is named with the date and time of the conversation.

## Viewing your history

1. In VS Code, open the file explorer (folder icon in Activity Bar)
2. Look for the `.specstory` folder
3. Open the `history` folder inside it
4. Click any `.md` file to read that conversation

**Note**: The `.specstory` folder starts with a dot, which means it is hidden by default on Mac and Linux. VS Code shows it anyway.

## Privacy

Your SpecStory history stays on your computer. It is NOT automatically uploaded anywhere **but only because of your .gitignore file.**

The `.gitignore` file in this project includes `.specstory/` which means:

- Your conversations will NOT be pushed to GitHub
- Only you can see your conversation history
- You control what parts (if any) you share
- Keeping the integrity of that file is super important

## Using history for your reflection

When completing your AI collaboration summary:

1. Open the `.specstory/history/` folder
2. Read through your conversations
3. Find the interactions that taught you the most
4. Summarize what you learned in your own words

You do not need to copy entire conversations—just reference the key moments and explain what you took away from them.

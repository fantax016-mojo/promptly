# Using Promptly with AI Agents

## Overview

Promptly is designed to be **agent-friendly**. The JSON-based structure makes it easy for AI agents (like Claude, ChatGPT, or custom tools) to discover, parse, and use prompts.

## Structure

```
prompts/
├── coding/
│   ├── refactoring.json
│   ├── debugging.json
│   └── documentation.json
├── content/
│   ├── copywriting.json
│   ├── social_media.json
│   └── blog_posts.json
├── analysis/
│   ├── research.json
│   └── summarization.json
└── creative/
    ├── brainstorming.json
    └── storytelling.json
```

## JSON Format

Each prompt file follows this structure:

```json
{
  "id": "refactor-code",
  "name": "Code Refactoring",
  "description": "Refactor code for readability and performance",
  "category": "coding",
  "tags": ["refactoring", "quality"],
  "system_prompt": "You are an expert code refactoring specialist.",
  "user_prompt": "Refactor this {language} code:\n\n{code}",
  "variables": ["code", "language"],
  "examples": [
    {
      "input": {"code": "function add(a,b){return a+b;}", "language": "JavaScript"},
      "output": "const add = (a, b) => a + b;"
    }
  ]
}
```

### Fields

| Field | Purpose |
|-------|---------|
| `id` | Unique identifier for the prompt |
| `name` | Human-readable title |
| `description` | What the prompt does |
| `category` | Folder category (coding, content, analysis, creative) |
| `tags` | Keywords for discovery |
| `system_prompt` | Role/context for the AI |
| `user_prompt` | Template with `{variable}` placeholders |
| `variables` | List of required variables |
| `examples` | Input/output examples |

## How Agents Use Promptly

### 1. **Discovery**
Agents can scan the `prompts/` directory to find available prompts by category and tags.

### 2. **Parsing**
The JSON structure is machine-readable, making it easy to extract and combine prompts.

### 3. **Variable Substitution**
Agents replace `{variable}` placeholders with actual values using the `variables` field.

### 4. **Chaining**
Multiple prompts can be chained together for complex workflows.

## Example Usage

**Agent Task:** "Help me refactor some code"

1. Agent loads `prompts/coding/refactoring.json`
2. Agent fills in `{language}` and `{code}` variables
3. Agent uses `system_prompt` + formatted `user_prompt` in LLM call
4. Returns refactored code

## Contributing

To add a new prompt:

1. Choose the appropriate category folder (or create a new one)
2. Create a new `.json` file with a descriptive name
3. Follow the JSON format above
4. Include at least one example
5. Submit a PR

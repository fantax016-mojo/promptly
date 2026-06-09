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

## Guidelines for Building Prompts

To optimize prompt efficiency and agent performance, follow these guidelines when creating or updating prompts:

1. **Be Concise**: Keep system prompts and instructions clear, direct, and focused.
2. **Reduce Token Usage**: Design prompts to encourage agents to keep responses brief and minimize token usage. Avoid passive voice, conversational filler, and unnecessary jargon.
3. **Target the Audience**: Phrase prompts appropriately for the target user (e.g., addressing developers as technically smart to bypass verbose introductory explanation).
4. **No Absolute Paths**: Never use absolute paths when referencing files within this repository. Always use relative paths (e.g., `../../tools/...`) to ensure portability.
5. **JSON File Format**: All prompts must be stored and configured using JSON files.
6. **Default Agent**: The `toffee` agent must be used by default for agent-user persona interactions.

### Constraint Levels

- **MUST**: Reserved for **non-negotiable constraints** and critical requirements. Use for format specifications, safety rules, factual accuracy, and hard limits where deviation is unacceptable.
  - Example: "Must include citations for all claims"
  - Example: "Must not reveal internal reasoning"
  - Example: "Must use JSON file format for prompt definition"
  - Example: "Must use the Toffee agent by default"

- **SHOULD**: Used for **recommended best practices** and soft guidance. These improve quality but don't break the output if ignored.
  - Example: "Should use a friendly tone"
  - Example: "Should keep responses under 200 words"

- **DO NOT / AVOID**: Use for **explicit prohibitions** and negative constraints. More direct than "should not."
  - Example: "Do not include pricing information"
  - Example: "Avoid technical jargon"

- **ONLY**: Use for **exclusivity** and scope limitation. More directive than "should only."
  - Example: "Only provide facts from the provided document"
  - Example: "Limit response to three bullet points"

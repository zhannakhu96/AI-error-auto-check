# AI Coding & Anti-Hallucination Guidelines

## Core Rules
1. **Never guess APIs or dependencies:** Only use packages explicitly listed in `package.json` / `requirements.txt`. If a new package is required, ask for approval first.
2. **Verify file paths:** Before importing internal modules, verify the exact file path exists in the workspace.
3. **Admit uncertainty:** If requirements or existing code behavior are ambiguous, ask clarifying questions rather than assuming implementation details.

## Code Quality & Verification
- Always include strict type annotations (TypeScript / Python type hints).
- Write unit tests covering edge cases for every new function.
- Keep functions small, modular, and focused on a single responsibility.

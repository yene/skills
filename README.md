# skills

Reusable agent skills for development and API design. Each skill includes a
`SKILL.md` file with discovery metadata and instructions.

| Skill | Use when |
| --- | --- |
| [Python](skills/python/SKILL.md) | Writing, debugging, refactoring, or reviewing Python code. |
| [JavaScript](skills/javascript/SKILL.md) | Working on JavaScript or TypeScript in browsers or Node.js. |
| [Swift](skills/swift/SKILL.md) | Working on Swift applications, libraries, or Swift packages. |
| [API design](skills/api-design/SKILL.md) | Designing, reviewing, or evolving HTTP APIs and their contracts. |

## Usage

Install the desired skill directories in your agent's supported skill location,
preserving each directory's `SKILL.md`. Select the skill explicitly or let the
agent match the task to its description. Language skills can be combined with
the API design skill when implementing an API.
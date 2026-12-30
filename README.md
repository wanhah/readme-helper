# README Helper

A Cursor plugin for generating clear, accurate, and professional project documentation.

README Helper helps developers create, review, improve, and maintain high-quality `README.md` files.

## Features

- **Project Analysis** — Analyze source code, project structure, configuration files, and dependencies.
- **README Generation** — Generate structured Markdown documentation.
- **Technology Detection** — Identify programming languages, frameworks, and dependencies from available files.
- **Installation Instructions** — Document installation and configuration steps based on actual project information.
- **Usage Examples** — Create practical usage instructions and examples.
- **README Improvement** — Review and improve existing documentation.
- **Accuracy First** — Never invent project features, commands, dependencies, or configuration details.

## Included Skill

### readme-writer

The `readme-writer` skill provides a structured documentation workflow.

It can:

1. Analyze available project files.
2. Identify project purpose and key features.
3. Extract technology stack and dependencies.
4. Identify missing or uncertain information.
5. Generate a structured README.md.
6. Review and improve existing documentation.

## Project Structure

```text
readme-helper/
├── .cursor-plugin/
│   └── plugin.json
├── skills/
│   └── readme-writer/
│       └── SKILL.md
└── README.md
```

## Requirements

- A compatible Cursor environment.
- Access to the project repository.

## Installation

This project is currently under development.

Installation instructions will be added after validation in a compatible Cursor environment.

## Usage

After installing the plugin in a compatible Cursor environment, you can ask:

```text
Analyze this project and generate a professional README.md.
```

You can also ask:

```text
Improve my existing README.md.
```

Or:

```text
Review the project structure and update the installation instructions.
```

## Documentation Principles

- Use actual project information.
- Keep documentation clear and organized.
- Never invent missing technical details.
- Identify unknown information clearly.
- Provide practical examples when supported by project files.
- Keep documentation easy to maintain.

## Development Status

- [x] Create plugin manifest.
- [x] Create readme-writer skill.
- [ ] Create root project README.
- [ ] Validate plugin structure.
- [ ] Test in Cursor.
- [ ] Improve documentation workflow.

## Contributing

Suggestions and improvements are welcome.

Please open an issue or submit a pull request.

## License

No license has been selected yet.

## Project Information

- **Project:** README Helper
- **Plugin ID:** readme-helper
- **Version:** 0.1.0
- **Primary Skill:** readme-writer
- **Platform:** Cursor

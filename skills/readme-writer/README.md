# README Helper

**A Cursor plugin for generating clear, professional project documentation.**

README Helper is a Cursor plugin project designed to help developers create, improve, and maintain high-quality `README.md` files.

## Features

- **Project Analysis** — Understand project structure, source code, configuration files, and dependencies.
- **README Generation** — Generate clear and professional Markdown documentation.
- **Technology Stack Detection** — Identify programming languages, frameworks, and dependencies from available project files.
- **Installation Instructions** — Organize installation and configuration instructions based on actual project information.
- **Usage Examples** — Help create practical usage instructions and examples.
- **README Improvement** — Review, update, and improve existing documentation.
- **Accuracy First** — Avoid inventing project features, commands, dependencies, or configuration details.

## Skill Capabilities

The `readme-writer` skill guides the documentation workflow:

1. Analyze available project files.
2. Identify project purpose and key features.
3. Extract technical stack and dependencies.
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

## Getting Started

### Requirements

- Cursor environment compatible with the plugin format.
- Access to the project repository.

### Installation

This project is currently under development.

Once the plugin is validated in a compatible Cursor environment, installation instructions will be added here.

### Usage

After the plugin and skill are installed in a compatible Cursor environment, you can ask the assistant:

```text
Analyze this project and generate a professional README.md.
```

You can also request:

```text
Improve my existing README.md.
```

Or:

```text
Review the project structure and update the installation instructions.
```

The `readme-writer` skill provides the documentation workflow for these tasks.

## Documentation Principles

README Helper follows these principles:

- Use actual project information.
- Keep documentation clear and organized.
- Do not invent missing technical details.
- Mark unknown information clearly.
- Use practical examples where possible.
- Keep documentation easy to maintain.

## Development Status

<text>**Current status: Initial development**</text>

Completed:

- [x] Create plugin configuration.
- [x] Create `readme-writer` skill.
- [ ] Create project documentation.
- [ ] Validate plugin structure.
- [ ] Test the plugin in Cursor.
- [ ] Improve README generation workflow.

## Contributing

Suggestions, bug reports, and improvements are welcome.

Please open an issue or submit a pull request.

## License

No license has been selected yet.

## Project Information

- **Project Name:** README Helper
- **Plugin Name:** readme-helper
- **Version:** 0.1.0
- **Primary Skill:** readme-writer
- **Format:** Cursor Plugin

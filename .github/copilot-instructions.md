# Copilot Instructions for Greenfield

This document provides guidance for GitHub Copilot when working with the Greenfield repository.

## Project Overview

Greenfield is a new project repository. This repository serves as a starting point for future development.

## Project Structure

```
Greenfield/
├── .github/              # GitHub configuration and workflows
│   └── copilot-instructions.md
└── README.md            # Project documentation
```

As the project grows, maintain a clear directory structure:
- `/src/` - Source code files
- `/tests/` - Test files
- `/docs/` - Additional documentation
- `/config/` - Configuration files
- `/scripts/` - Utility scripts

## Coding Conventions

### General Guidelines
- Write clear, self-documenting code with meaningful variable and function names
- Keep functions small and focused on a single responsibility
- Add comments only when necessary to explain complex logic or business rules
- Follow the principle of "Don't Repeat Yourself" (DRY)
- Write code that is easy to test and maintain

### Code Style
- Use consistent indentation (specify tabs or spaces based on project needs)
- Follow language-specific style guides (e.g., PEP 8 for Python, ESLint for JavaScript)
- Use meaningful commit messages following conventional commits format
- Keep lines to a reasonable length (80-120 characters)

### Naming Conventions
- Use descriptive names that convey purpose
- Follow language-specific naming conventions:
  - camelCase for JavaScript/TypeScript functions and variables
  - PascalCase for classes and components
  - UPPER_CASE for constants
  - snake_case for Python functions and variables

## Testing Framework

### Test Structure
- Place tests in a `/tests/` or `__tests__/` directory
- Name test files with `.test` or `.spec` suffix (e.g., `example.test.js`)
- Organize tests to mirror the source code structure

### Testing Guidelines
- Write unit tests for individual functions and components
- Write integration tests for feature workflows
- Aim for meaningful test coverage, focusing on critical paths
- Use descriptive test names that explain what is being tested
- Follow the Arrange-Act-Assert (AAA) pattern

### Running Tests
```bash
# Test command will be added once a test framework is configured
# Example: npm test, pytest, cargo test, etc.
```

## Building and Running the Project

### Prerequisites
- List required software, tools, and dependencies
- Specify required versions (e.g., Node.js 18+, Python 3.9+)

### Setup
```bash
# Clone the repository
git clone https://github.com/hnguyen12-dtlogic/Greenfield.git
cd Greenfield

# Install dependencies (command will be added once dependencies are defined)
# Example: npm install, pip install -r requirements.txt, etc.
```

### Development
```bash
# Start development server (command will be added)
# Example: npm run dev, python manage.py runserver, etc.
```

### Building
```bash
# Build the project (command will be added)
# Example: npm run build, cargo build --release, etc.
```

### Running
```bash
# Run the application (command will be added)
# Example: npm start, python app.py, etc.
```

## Development Workflow

### Branch Strategy
- `main` - Production-ready code
- Feature branches - Use descriptive names: `feature/description`
- Bug fix branches - Use format: `fix/description`
- Always create pull requests for code review before merging

### Before Committing
1. Run linter/formatter (when configured)
2. Run tests to ensure nothing is broken
3. Update documentation if needed
4. Write clear commit messages

### Pull Request Guidelines
- Provide a clear description of changes
- Reference related issues
- Ensure CI/CD checks pass
- Request review from team members
- Keep PRs focused and reasonably sized

## Additional Resources

- [README.md](../README.md) - Project documentation
- Update this section with links to:
  - API documentation
  - Architecture decisions
  - Deployment guides
  - Contributing guidelines

## Notes for Copilot

- This is a greenfield project; conventions will evolve as the codebase grows
- Always prioritize code clarity and maintainability
- Suggest best practices appropriate for the technology stack in use
- When in doubt, ask for clarification rather than making assumptions
- Keep security and performance in mind when generating code

# CLAUDE.md - AI Assistant Guide for wf1

This document provides guidance for AI assistants working with this codebase.

## Project Overview

**Repository**: wf1
**Status**: New project (initial setup)
**Last Updated**: 2025-11-23

> This is a newly initialized repository. Update this section as the project develops.

## Quick Reference

```bash
# Common commands (update as project develops)
# npm install        # Install dependencies
# npm run dev        # Start development server
# npm run build      # Build for production
# npm test           # Run tests
# npm run lint       # Run linter
```

## Project Structure

```
wf1/
├── CLAUDE.md          # AI assistant guide (this file)
├── README.md          # Project documentation (to be created)
├── src/               # Source code (to be created)
├── tests/             # Test files (to be created)
└── ...                # Additional directories as needed
```

> Update this structure diagram as the project evolves.

## Development Workflow

### Getting Started

1. Clone the repository
2. Install dependencies (command TBD)
3. Set up environment variables if needed
4. Run the development server

### Code Style & Conventions

- Follow consistent naming conventions
- Write clear, self-documenting code
- Add comments for complex logic only
- Keep functions focused and small

### Testing

- Write tests for new features
- Run tests before committing
- Maintain test coverage

### Git Workflow

- Create feature branches from main
- Use descriptive commit messages
- Keep commits atomic and focused
- Request reviews for significant changes

## AI Assistant Guidelines

### When Making Changes

1. **Read before editing**: Always read existing code before making modifications
2. **Minimal changes**: Only make changes that are directly requested or clearly necessary
3. **Avoid over-engineering**: Keep solutions simple and focused
4. **Test your changes**: Run tests after modifications when available
5. **Preserve style**: Match existing code style and conventions

### Do NOT

- Add features beyond what was requested
- Refactor code that wasn't part of the task
- Add unnecessary comments or documentation
- Introduce new dependencies without clear justification
- Make assumptions about requirements - ask for clarification

### Commit Messages

Use clear, descriptive commit messages:

```
feat: Add user authentication system
fix: Resolve null pointer in data processing
docs: Update API documentation
refactor: Simplify database connection logic
test: Add unit tests for payment module
```

### Security Considerations

- Never commit secrets, API keys, or credentials
- Validate user input at system boundaries
- Be cautious with sensitive data handling
- Review code for common vulnerabilities (OWASP top 10)

## Configuration Files

> Document configuration files as they are added to the project.

| File | Purpose |
|------|---------|
| `package.json` | Node.js dependencies and scripts (if applicable) |
| `tsconfig.json` | TypeScript configuration (if applicable) |
| `.env.example` | Environment variable template |
| `.gitignore` | Git ignore patterns |

## Dependencies

> Document key dependencies as they are added.

## Architecture Notes

> Add architecture documentation as the project develops.

## Troubleshooting

> Add common issues and solutions as they are discovered.

## Additional Resources

- Project README (to be created)
- API Documentation (to be created)
- Contributing Guidelines (to be created)

---

*This CLAUDE.md file should be updated as the project evolves to reflect the current state of the codebase, conventions, and workflows.*

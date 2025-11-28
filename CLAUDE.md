# CLAUDE.md - AI Assistant Guide for PingLine

This document provides comprehensive guidance for AI assistants working on the PingLine codebase. It covers project structure, development workflows, conventions, and best practices.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Code Conventions](#code-conventions)
5. [Git Workflow](#git-workflow)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Project Overview

**Project Name:** PingLine

**Status:** New/In Development

**Description:** [To be updated as project develops]

### Tech Stack

[To be updated as technology choices are made]

Potential areas:
- **Frontend:** [Framework/Library TBD]
- **Backend:** [Framework/Language TBD]
- **Database:** [Database TBD]
- **Build Tools:** [Tools TBD]
- **Testing:** [Framework TBD]

---

## Codebase Structure

This section will be updated as the project structure emerges. Common patterns to watch for:

```
PingLine/
├── src/                    # Source code
│   ├── components/         # UI components (if applicable)
│   ├── services/          # Business logic
│   ├── utils/             # Utility functions
│   ├── models/            # Data models
│   └── config/            # Configuration files
├── tests/                 # Test files
├── docs/                  # Documentation
├── public/                # Static assets (if applicable)
└── scripts/               # Build/deployment scripts
```

### Key Directories

[To be populated as directories are created]

### Entry Points

[To be populated as entry points are identified]

---

## Development Workflows

### Setting Up Development Environment

```bash
# Clone the repository
git clone <repository-url>
cd PingLine

# Install dependencies (once package manager is established)
# npm install / yarn install / pip install -r requirements.txt / etc.

# Set up environment variables
# cp .env.example .env

# Run development server
# npm run dev / yarn dev / etc.
```

### Before Making Changes

1. **Always read existing code first** - Never propose changes to code you haven't read
2. **Understand context** - Check related files and dependencies
3. **Review recent commits** - Use `git log` to understand recent changes
4. **Check for existing patterns** - Follow established patterns in the codebase

### Making Changes

1. **Create or switch to feature branch**
   ```bash
   git checkout -b feature/descriptive-name
   ```

2. **Make focused, incremental changes**
   - One logical change per commit
   - Keep changes small and reviewable
   - Avoid refactoring unrelated code

3. **Test your changes**
   - Run existing tests
   - Add new tests for new functionality
   - Verify manually when appropriate

4. **Commit with clear messages**
   ```bash
   git add <files>
   git commit -m "verb: concise description of what and why"
   ```

---

## Code Conventions

### General Principles

1. **Simplicity First**
   - Avoid over-engineering
   - Don't add features beyond what's requested
   - Keep solutions simple and focused

2. **Security**
   - Watch for common vulnerabilities (XSS, SQL injection, command injection, etc.)
   - Validate input at system boundaries
   - Don't add unnecessary error handling for impossible scenarios

3. **No Premature Optimization**
   - Don't create abstractions for one-time operations
   - Three similar lines are better than a premature abstraction
   - Only optimize when there's a proven need

### Code Style

[To be updated based on project language/framework]

- Follow existing formatting in the file you're editing
- Use consistent naming conventions
- Prefer descriptive names over comments
- Only comment when logic isn't self-evident

### File Organization

- Group related functionality together
- Keep files focused on a single responsibility
- Use clear, descriptive file names
- Avoid deeply nested directory structures

---

## Git Workflow

### Branch Naming

- `feature/description` - New features
- `fix/description` - Bug fixes
- `refactor/description` - Code refactoring
- `docs/description` - Documentation updates
- `claude/` prefix - AI-assisted development branches

### Commit Message Format

```
<type>: <concise description>

[Optional detailed explanation]
[Why the change was made]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code restructuring without behavior change
- `docs`: Documentation changes
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Commit Guidelines

- Write in present tense ("add feature" not "added feature")
- Keep first line under 72 characters
- Focus on WHY rather than WHAT
- Reference issue numbers when applicable

### Working with Remote

```bash
# Fetch latest changes
git fetch origin <branch-name>

# Pull with rebase
git pull --rebase origin <branch-name>

# Push to remote (with upstream tracking)
git push -u origin <branch-name>

# For claude/ branches: ensure branch name format is correct
# Pattern: claude/claude-md-<session-id>
```

### Network Retry Policy

For git operations (push/pull/fetch), retry up to 4 times with exponential backoff on network failures:
- 1st retry: 2 seconds
- 2nd retry: 4 seconds
- 3rd retry: 8 seconds
- 4th retry: 16 seconds

---

## Testing Guidelines

### Test Organization

[To be updated based on testing framework choice]

- Unit tests for individual functions/methods
- Integration tests for component interactions
- End-to-end tests for critical user flows

### Running Tests

```bash
# Run all tests
# [command TBD]

# Run specific test file
# [command TBD]

# Run tests in watch mode
# [command TBD]

# Run with coverage
# [command TBD]
```

### Writing Tests

- Test behavior, not implementation
- Use descriptive test names
- Arrange-Act-Assert pattern
- Keep tests isolated and independent
- Mock external dependencies

---

## Common Tasks

### Adding a New Feature

1. Read relevant existing code
2. Plan the implementation (use TodoWrite for complex tasks)
3. Create necessary files following existing patterns
4. Implement the feature incrementally
5. Add/update tests
6. Update documentation if needed
7. Commit with clear message

### Fixing a Bug

1. Reproduce the bug
2. Locate the problematic code
3. Understand why it's failing
4. Implement the minimal fix
5. Add regression test
6. Verify the fix
7. Commit with reference to issue

### Refactoring Code

1. Ensure tests exist for the code being refactored
2. Make small, incremental changes
3. Run tests after each change
4. Don't change behavior while refactoring
5. Commit frequently

### Updating Dependencies

```bash
# [Commands will depend on package manager]
# Check for outdated packages
# Update packages
# Test thoroughly after updates
# Update lock file
```

---

## Troubleshooting

### Common Issues

[To be populated as common issues are identified]

### Debug Techniques

1. **Read error messages carefully** - They usually tell you exactly what's wrong
2. **Check recent changes** - Use `git diff` to see what changed
3. **Isolate the problem** - Narrow down where the issue occurs
4. **Check logs** - Look for error messages and warnings
5. **Verify environment** - Ensure all dependencies are installed

### Getting Help

- Check existing documentation
- Search commit history for similar changes
- Review related code for patterns
- Look for existing tests that demonstrate usage

---

## AI Assistant Specific Guidelines

### Tool Usage

1. **Use specialized tools** over bash commands when available
   - `Read` for reading files (not `cat`)
   - `Edit` for modifying files (not `sed`/`awk`)
   - `Write` for creating files (not `echo >`)
   - `Grep` for searching (not bash `grep`)
   - `Glob` for finding files (not `find`)

2. **Parallel execution** when possible
   - Make independent tool calls together
   - Only sequential when dependencies exist

3. **Task management**
   - Use TodoWrite for multi-step tasks
   - Update task status in real-time
   - Mark tasks complete immediately when done
   - Only one task in_progress at a time

### Code Analysis Before Changes

**Always do this before making changes:**

```bash
# Check git status
git status

# See recent commits
git log --oneline -10

# Understand current diff
git diff
```

### Security Checklist

Before committing, verify:
- [ ] No hardcoded secrets or credentials
- [ ] No SQL injection vulnerabilities
- [ ] No command injection risks
- [ ] No XSS vulnerabilities
- [ ] Input validation at boundaries
- [ ] Proper error handling (without exposing sensitive info)

### Anti-Patterns to Avoid

1. **Don't guess** - Read files before modifying
2. **Don't over-engineer** - Keep it simple
3. **Don't add extras** - Only what's requested
4. **Don't create unnecessary files** - Prefer editing existing
5. **Don't use bash for file operations** - Use proper tools
6. **Don't commit without reading** - Review changes before committing
7. **Don't skip tests** - Always verify changes work

### Communication Style

- Be concise and clear
- Focus on facts, not validation
- No emoji unless requested
- Use markdown formatting for CLI output
- Reference code with `file:line` format
- Explain technical decisions objectively

---

## Project-Specific Notes

[This section will be populated with project-specific conventions, patterns, and important context as they emerge]

### Architecture Decisions

[To be documented as architectural decisions are made]

### Third-Party Services

[To be documented if external services are integrated]

### Performance Considerations

[To be documented as performance requirements emerge]

### Deployment

[To be documented when deployment process is established]

---

## Maintenance

This CLAUDE.md file should be updated when:
- New technologies or frameworks are adopted
- Project structure changes significantly
- New conventions are established
- Common issues and solutions are identified
- Development workflows evolve

**Last Updated:** 2025-11-28

**Version:** 1.0 (Initial)

---

## Quick Reference

### File References
Format: `path/to/file.ext:line_number`

Example: `src/main.js:42`

### Essential Commands

```bash
# Git status and recent changes
git status && git log --oneline -5

# Create and switch to new branch
git checkout -b branch-name

# Stage, commit, and push
git add . && git commit -m "message" && git push -u origin branch-name

# View changes before committing
git diff

# View staged changes
git diff --cached
```

### When in Doubt

1. Read the code first
2. Check existing patterns
3. Keep changes minimal
4. Test before committing
5. Write clear commit messages

---

*This guide is a living document. Update it as the project evolves.*

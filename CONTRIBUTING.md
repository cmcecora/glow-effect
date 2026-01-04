# Contributing to glow-effect

Thank you for your interest in contributing to glow-effect! This document provides guidelines and instructions for contributing.

## Getting Started

1. **Set up your environment**: Follow the instructions in [SETUP.md](SETUP.md) to connect your local directory to the repository.

2. **Fork the repository**: Click the "Fork" button at the top right of the repository page on GitHub.

3. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/glow-effect.git
   cd glow-effect
   ```

4. **Add the upstream repository**:
   ```bash
   git remote add upstream https://github.com/cmcecora/glow-effect.git
   ```

## Making Changes

### 1. Create a Branch

Always create a new branch for your changes:

```bash
git checkout -b feature/your-feature-name
```

Branch naming conventions:
- `feature/` - for new features
- `fix/` - for bug fixes
- `docs/` - for documentation changes
- `refactor/` - for code refactoring
- `test/` - for adding or updating tests

### 2. Make Your Changes

- Write clear, concise code
- Follow the existing code style and conventions
- Comment your code where necessary
- Keep changes focused and minimal

### 3. Test Your Changes

Before committing, make sure your changes work as expected:
- Test the functionality you've added or modified
- Ensure no existing functionality is broken
- If applicable, add tests for your changes

### 4. Commit Your Changes

Write clear commit messages:

```bash
git add .
git commit -m "Brief description of changes"
```

Commit message guidelines:
- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move file to..." not "Moves file to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests when applicable

Examples:
- `Add glow effect animation`
- `Fix color rendering bug`
- `Update documentation for setup process`

### 5. Keep Your Branch Up to Date

Regularly sync your branch with the upstream repository:

```bash
git fetch upstream
git rebase upstream/main
```

### 6. Push Your Changes

Push your branch to your fork:

```bash
git push origin feature/your-feature-name
```

## Submitting a Pull Request

1. Go to the original repository on GitHub
2. Click "New Pull Request"
3. Select your fork and branch
4. Fill in the pull request template:
   - **Title**: Clear, concise description of the change
   - **Description**: Explain what changes you made and why
   - **Related Issues**: Link any related issues
   - **Testing**: Describe how you tested the changes

5. Submit the pull request

## Pull Request Review Process

- A maintainer will review your pull request
- They may request changes or ask questions
- Make any requested changes and push them to your branch
- Once approved, a maintainer will merge your pull request

## Code Review Guidelines

When reviewing others' code:
- Be respectful and constructive
- Focus on the code, not the person
- Explain your reasoning
- Suggest alternatives when possible
- Approve when the code meets standards

## Reporting Issues

If you find a bug or have a feature request:

1. Check if the issue already exists
2. If not, create a new issue with:
   - Clear, descriptive title
   - Detailed description
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Screenshots if applicable
   - Environment information (OS, browser, etc.)

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Accept constructive criticism
- Focus on what's best for the community
- Show empathy towards other community members

## Questions?

If you have questions about contributing, feel free to:
- Open an issue with the question label
- Contact the maintainers
- Check existing documentation

## License

By contributing to glow-effect, you agree that your contributions will be licensed under the same license as the project.

Thank you for contributing! 🎉

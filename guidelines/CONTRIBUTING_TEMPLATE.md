# Contributing to [Project Name]

Thanks for your interest in contributing! This document explains how to get involved.

## Quick Links

- **Issue Tracker**: [link to issues]
- **Documentation**: [link to docs]
- **Main Contact**: [maintainer email or GitHub handle]

## Branches

Branches let developers work on changes in isolation before merging them into the main codebase. This project uses two primary branches:

| Branch | Purpose |
|--------|---------|
| `main` | Stable releases. This is what users should install. |
| `develop` | Active development. New features and fixes go here first. |

If you're making a contribution, please branch off `develop` and submit your pull request back to `develop`.

## Getting Started

1. **Fork the repository** and clone your fork locally
2. **Set up your environment** following the instructions in the README
3. **Create a new branch** from `develop` for your work:
   ```bash
   git checkout develop
   git checkout -b feature/your-feature-name
   ```

## Making Changes

### Before You Start

- Check existing issues to see if someone's already working on it
- For larger changes, open an issue first to discuss your approach

### Code Style

<!-- Adapt this section for your language/tooling -->

We use [style checker] to maintain consistent code style. Please run it before committing:

```bash
# Example for Python
black .
flake8 .
```

### Testing

If you're adding new functionality, please include tests. Run the existing test suite to make sure nothing breaks:

```bash
# Example
pytest
```

## Submitting Your Work

### Pull Requests

1. **Push your branch** to your fork
2. **Open a pull request** against the `develop` branch
3. **Describe your changes**:
   - What the change does
   - Why it's needed
   - Any related issues (use "Closes #123" to auto-link)

We aim to review PRs within a reasonable timeframe, but it may take longer during busy periods.

### Issues

When opening an issue, please include:

- A clear, descriptive title
- Steps to reproduce (for bugs)
- Expected vs. actual behavior
- Your environment (OS, Python version, etc.)

## Labels

<!-- Customize based on how you use labels -->

| Label | Meaning |
|-------|---------|
| `bug` | Something isn't working |
| `enhancement` | New feature or improvement |
| `documentation` | Docs need updating |
| `good first issue` | Good for newcomers |
| `help wanted` | Extra attention needed |

## Code of Conduct

Please be respectful and constructive in all interactions. The [EC Code of Conduct](https://www.euclid-ec.org/consortium/diversity-and-conduct/) applies to all contributions.

If you encounter any issues, contact ECICOM via `#ecicom-github` on Slack.

## Questions?

Not sure where to start? Open an issue or reach out to the maintainers. We're happy to help.

# Standards

Important for maintainability. The code will run without these, but they help others (and future you) work with it.

We don't expect all of this on day one.

## Checklist

- [ ] One known working configuration documented
- [ ] Dependencies listed
- [ ] Basic contribution guide
- [ ] Quickstart or examples
- [ ] Passes a style checker
- [ ] Meaningful names
- [ ] Docstrings on user-facing functions

## Known Working Configuration

Beyond installation instructions, document at least one complete setup that's known to work: OS, interpreter/compiler version, key library versions. This gives users a fallback when something isn't working—they can match a verified environment exactly.

## Dependencies

List your top-level dependencies somewhere discoverable.

- **Python**: PyPI/conda-forge distribution is sufficient. Otherwise, include `pyproject.toml`.
- **Other languages**: requirements file, build script, or documented list.

## Contribution Guide

A basic `CONTRIBUTING.md` identifying the release branch and development branch (if different). See our [template](CONTRIBUTING_TEMPLATE.md).

## Quickstart

Help users get started: either a quickstart section in the README, or example scripts/notebooks. Something they can run in a few minutes.

## Code Style

Code should pass a style checker for the language (`black`/`ruff` for Python, `clang-format` for C++, etc.). Consistent style makes review easier.

## Naming and Docstrings

- Meaningful names for modules, classes, and functions
- Docstrings on user-facing functions explaining what they do

---

Need help? `#ecicom-github` on Slack.

# Desirables

Advanced features. None required—these are for repos that want to go further.

Many solid scientific packages don't have all of these, but they will make your package more robust and easier to maintain.

## Checklist

- [ ] CI/CD for cross-platform testing
- [ ] Reproducible environment (Docker/miniforge)
- [ ] CI-integrated style checking
- [ ] Auto-generated documentation
- [ ] Configuration via settings files
- [ ] No compiler warnings
- [ ] Detailed contribution guide
- [ ] Software DOI
- [ ] Unit tests with coverage
- [ ] Tutorials

## CI/CD for Cross-Platform Testing

Test across different OSes and language versions automatically. Catches compatibility issues before users hit them.

## Reproducible Environment

Docker container or environment file (e.g., miniforge/mamba) with pinned versions. Eliminates "works on my machine" problems.

## CI-Integrated Style Checking

Automatic style checks on PRs. Maintains consistency without manual review overhead.

## Auto-Generated Documentation

API docs generated from docstrings and deployed via CI. Keeps docs in sync with code.

## Configuration via Settings Files

Parameters in config files rather than hardcoded. Makes experiments reproducible.

## No Compiler Warnings

For C/C++/Fortran: clean compilation at reasonable warning levels.

## Detailed Contribution Guide

How to set up a dev environment, run tests, submit PRs. Lowers the barrier for contributors.

## Software DOI

A DOI for the software itself, ideally per release. Zenodo can mint these automatically from GitHub releases.

## Unit Tests with Coverage

Tests that verify functions work correctly, with coverage reporting to find gaps.

## Tutorials

Step-by-step guides for common workflows, beyond API reference.

---

Want help with any of these? `#ecicom-github` on Slack.

For a comprehensive intro to many of these practices, see Sam Farrens' [Scientific Software Development Demo](https://github.com/sfarrens/Scientific-Software-Dev-Demo).

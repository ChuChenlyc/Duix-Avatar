# Contributing to Duix.Avatar

Thank you for your interest in contributing to Duix.Avatar! This document explains how to report issues, set up a development environment, and submit pull requests.

## Reporting Bugs and Requesting Features

- Search the existing [Issues](https://github.com/ChuChenlyc/Duix-Avatar/issues) first to avoid duplicates.
- When filing a bug report, include:
  - Your operating system and version (see the system requirements in `README.md`)
  - Steps to reproduce the problem
  - Expected vs. actual behavior
  - Relevant logs or screenshots, if available
- For security vulnerabilities, please do **not** open a public issue. Follow the process in `SECURITY.md` if one is available, or contact the maintainers privately.

## Development Setup

1. Install **Node.js 18** (see the Dependencies section in `README.md`).
2. Clone the repository and install dependencies:
   ```bash
   npm install
   ```
3. Start the app in development mode:
   ```bash
   npm run dev
   ```

Note: full local deployment also requires the Docker images listed in `README.md`.

## Code Style

This project uses ESLint and Prettier. Before submitting, please run:

```bash
npm run lint
npm run format
```

## Submitting a Pull Request

1. Fork the repository and create a branch from `main`.
2. Keep changes focused: one logical change per pull request.
3. Describe the motivation and evidence for the change in the PR description.
4. Make sure `npm run lint` passes.
5. Be responsive to review feedback.

## License

By contributing, you agree that your contributions will be licensed under the terms of the `LICENSE` file in this repository (the DUIX.COM Community License Agreement). Please read it before contributing, especially the redistribution and attribution requirements.

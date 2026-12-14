# Contributing

Thanks for helping improve EnvGuard.

## Local setup

EnvGuard is a self-contained HTML file. No dependencies or build tools are required:

1. Fork the repository and create a focused feature branch.
2. Open `index.html` in a modern browser.
3. Exercise the changed behavior with safe sample values.
4. Open a pull request describing the change and how you verified it.

## Project expectations

- Keep all parsing and scanning local to the browser. Do not add network requests, analytics, or browser-storage persistence.
- Never include real credentials in examples, screenshots, tests, or issue descriptions.
- Do not display raw secret values in findings or exported reports.
- Keep the app self-contained and dependency-free.
- Update the README when user-visible behavior changes.

For larger changes, please open an issue first to discuss the approach.

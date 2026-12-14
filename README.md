# EnvGuard

EnvGuard is a single-file, zero-dependency `.env` auditor and safe `.env.example` generator. It runs in your browser and is designed to work offline.

**Live app:** [alexofhtek.github.io/envguard](https://alexofhtek.github.io/envguard/)  
**License:** MIT

## Use it

Open [`index.html`](./index.html) in a modern browser, then paste an environment file into the Audit tab. Nothing is uploaded or saved in browser storage. The page uses a restrictive Content Security Policy that blocks connections.

Try a sample preset to explore the parser and scanner without using real credentials.

## Features

- Scans for AWS access key IDs, Stripe secret/restricted keys, GitHub tokens, OpenAI and Anthropic keys, JWT-shaped values, private-key blocks, database URLs with passwords, and high-entropy values.
- Audits duplicate variables, empty values, and common assignment/quote syntax errors.
- Calculates a live Security Health Score from the audit findings.
- Generates a shareable `.env.example`, retaining comments while replacing sensitive values with type-aware placeholders.
- Compares `.env` and `.env.example` keys without showing their values.
- Copies or downloads `.env.example`, a metadata-only JSON report, and `env.d.ts`.

The scanner is heuristic, not a guarantee that a file is safe. Review generated templates and reports before sharing them, and rotate any credentials that may have been exposed. Do not treat a clean score as proof that a configuration contains no secrets.

## Development

There is no install or build step. Edit `index.html` and open it directly in a browser. Keep the app self-contained and ensure all analysis stays client-side.

GitHub Pages deploys the repository root from the `main` branch through the workflow in [`.github/workflows/ci.yml`](./.github/workflows/ci.yml).

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Bug reports, feature ideas, and pull requests are welcome.

## License

Released under the [MIT License](./LICENSE).

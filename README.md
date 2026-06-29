# env-example-doctor

A zero-dependency CLI that audits `.env.example` files for safe placeholders, missing descriptions, real secret leaks, duplicate keys, weak defaults, and onboarding-ready configuration docs.

```bash
npx env-example-doctor .env.example --profile strict
npx env-example-doctor .env.example --format markdown
```

## Why people use it

A good `.env.example` makes a project easy to run. A bad one leaks secrets, misses required variables, uses unclear defaults, or leaves new contributors guessing. This tool gives maintainers a fast local/CI check for configuration hygiene and developer onboarding.

## Checks

- File is not empty and contains `KEY=value` entries.
- Keys use uppercase `SNAKE_CASE`.
- Duplicate keys are rejected.
- Secret-looking keys use placeholders, not real values.
- Real-looking tokens, AWS keys, GitHub tokens, JWTs, and private keys are flagged.
- URL variables are absolute and avoid non-HTTPS production-looking defaults.
- `PORT` values are numeric.
- `export KEY=value` syntax is warned because many dotenv tools expect plain assignments.
- Strict mode expects comments explaining variables.
- Strict mode expects copy instructions such as `cp .env.example .env`.
- Common onboarding variables such as `NODE_ENV`, `PORT`, `LOG_LEVEL`, and database config are checked or suggested.

## CLI

```text
env-example-doctor <.env.example> [options]
  --profile <basic|strict>
  --format <text|json|markdown>
  --fail-on-error
  --fail-on-warning
```

## CI example

```yaml
- run: npx env-example-doctor .env.example --profile strict --fail-on-warning
```

## Good fit for

- Node.js apps
- SaaS starters
- API servers
- Full-stack templates
- Open-source projects that want safer onboarding

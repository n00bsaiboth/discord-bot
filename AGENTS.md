# AGENTS.md

## Project Overview

This project is `discord-bot-v2`, a Discord bot based on the official Discord.js v14 guide:
https://discordjs.guide/legacy#before-you-begin

Maintain a lightweight, modular and secure application. Preserve existing behavior and follow established project conventions.

## Technology Stack

- Node.js 24 LTS (current Docker baseline)
- JavaScript with CommonJS (`require` and `module.exports`)
- Discord.js ^14.29.0
- dotenv ^18.0.10
- ESLint ^10.17.0 and @eslint/js ^10.0.1
- npm and Docker Compose
- ISC license

Do not migrate to TypeScript, ES modules, another package manager or framework without explicit approval. Treat package.json and the lockfile as the source of truth for dependencies.

## Project Structure

Inspect the repository before making changes. Typical guide conventions include:

```text
.
├── commands/           # Slash command modules, possibly grouped by category
├── events/             # Discord event handlers
├── deploy-commands.js  # Command registration, if present
├── index.js            # Application entry point
├── package.json
├── package-lock.json
├── eslint.config.js    # If present
├── Dockerfile
├── docker-compose.yml
├── .env                # Local secrets; never commit
├── .env.example        # Safe placeholders, if present
└── AGENTS.md
```

This tree is illustrative, not a verified inventory. Preserve actual file names, module contracts and directory organization. Do not create missing directories solely to match this example.

## Development Commands

Run commands from the repository root:

```bash
npm ci                 # When a valid package-lock.json exists
npm start              # Start the bot locally with authorized credentials
npx eslint .           # Run lint checks when configuration is available
npx eslint . --fix     # Apply lint fixes only when appropriate
node --check index.js  # Check entry-point syntax
```

The existing `npm test` script is a failing placeholder, not a working test suite. Do not report tests as passing or remove the placeholder to conceal missing coverage. Add tests for new logic where practical; ask before introducing a new testing framework.

## Coding Standards

- Follow the existing ESLint configuration and surrounding code style.
- Use CommonJS consistently and prefer `const` over `let` where possible.
- Prefer async/await for asynchronous operations and handle rejected promises.
- Use descriptive names, small functions and clear module boundaries.
- Avoid duplicated logic, unnecessary abstractions and dependencies.
- Comment non-obvious decisions rather than restating the code.
- Keep changes focused on the requested task; avoid unrelated formatting or refactoring.

## Discord Bot Architecture

- Keep client initialization and shared setup in the existing entry point.
- Follow existing command and event loaders. Where the guide pattern is used, command modules export `data` and `execute`; event modules export `name`, `execute` and optionally `once`.
- Use Discord.js v14 APIs, builders and constants. Do not copy examples targeting older major versions without adapting them.
- Keep command registration separate from normal startup when the repository follows that pattern.
- Preserve existing command names, options, permissions and public behavior unless changes are requested.
- Do not register duplicate event listeners or create unnecessary Discord clients.

## Interactions and Events

- Check interaction types before using type-specific methods.
- Acknowledge interactions within Discord's response deadline (normally three seconds); defer replies for longer operations.
- Use reply, editReply and followUp appropriately; avoid acknowledging an interaction twice.
- Use ephemeral responses for sensitive or user-specific information where appropriate.
- Validate command input and check both user and bot permissions before privileged actions.
- Request only necessary gateway intents, including privileged intents only when justified and authorized.
- Respect Discord rate limits and rely on the library's rate-limit handling. Avoid uncontrolled retries, polling and mass messaging.
- Use test guilds for command registration and integration testing whenever available.
- Do not register or overwrite global or guild commands without explicit authorization. Registration may replace existing command definitions.

## Environment Variables and Security

- Inspect existing environment variable names and preserve their contracts.
- Load local configuration with dotenv where required; Docker Compose injects variables through `env_file: .env`.
- Never hardcode, commit, print or expose bot tokens, credentials or sensitive configuration.
- Never read or transmit actual secret values unnecessarily. Use redacted examples and placeholders.
- Keep `.env` and other secret-bearing files out of Git and Docker build contexts using `.gitignore` and `.dockerignore`.
- Validate required configuration at startup without exposing values.
- Use least-privilege Discord permissions; do not request Administrator by default.
- Treat Discord messages, interaction input and external data as untrusted. Do not execute user-supplied code or shell commands.
- Avoid logging private messages, tokens or unnecessary personal data.
- Never disable security checks merely to make a command work.

## Error Handling and Logging

- Handle failures in asynchronous command and event handlers.
- Provide safe, concise user-facing errors and useful diagnostic logs.
- Handle already acknowledged interactions appropriately when reporting errors.
- Do not silently swallow exceptions or expose stack traces to Discord users.
- Log startup, readiness and significant failures without leaking secrets.
- Where appropriate, support graceful shutdown on SIGTERM and SIGINT, including destroying the Discord client and closing other resources.
- Avoid infinite retry loops and do not treat fatal errors as successful execution.

## Docker and Deployment

The existing deployment uses `node:24-alpine`, `/app`, `npm ci --omit=dev`, `npm start`, and the Compose service and container name `discord-bot`. Compose uses `restart: unless-stopped` and `.env` as its environment file.

```bash
docker compose config --quiet
docker compose build
docker compose up -d
docker compose ps
docker compose logs --tail=100 discord-bot
docker compose logs -f discord-bot
```

- Preserve the existing deployment contract unless explicitly asked to change it.
- Keep development dependencies out of the production image.
- Prefer reproducible builds with `npm ci --omit=dev` when a valid lockfile exists; propose Dockerfile changes separately.
- Do not bake credentials into images or build arguments.
- The gateway-based bot normally requires outbound connectivity, not published inbound ports. Do not expose ports unnecessarily.
- Do not run simultaneous local and container instances using the same production bot token unless explicitly intended.
- Propose supported Node.js LTS upgrades, non-root execution and Docker hardening separately; do not silently change the runtime baseline.
- Do not deploy, restart production containers, prune Docker resources or modify VPS configuration without approval.
- Do not print fully resolved Compose configuration if it could reveal secrets.

## Dependency Management

- Use npm and preserve package-lock.json when present.
- Add dependencies only when justified; prefer existing libraries and Node.js built-ins.
- Review compatibility with the current runtime and Discord.js major version.
- Use `npm audit` to investigate known vulnerabilities when appropriate.
- Never run `npm audit fix --force` or perform broad dependency upgrades without approval.
- Explain dependency and lockfile changes in the final summary.

## Git and Version Control

- Inspect the working tree before editing and preserve existing user changes.
- Never commit secrets, node_modules or generated artifacts unnecessarily.
- Do not commit, push, force-push, reset, clean or rewrite history without explicit permission.
- Keep diffs focused and review changes before completing the task.

## AI Agent Guidelines

- Read this file, package.json, relevant configuration and source files before editing.
- Follow more specific repository instructions where applicable.
- Prefer the smallest maintainable solution that meets the request.
- Do not invent configuration values, command contracts, files or successful test results.
- Ask before destructive operations, breaking changes, new infrastructure or external side effects.
- Do not interact with live Discord servers, send messages, register commands or use production credentials without authorization.
- Use mocked or isolated validation when possible.
- Update relevant documentation when behavior or configuration changes.

## Definition of Done

Before completing a task:

1. Review the diff for correctness, scope and security.
2. Run applicable syntax checks and ESLint using the existing configuration.
3. Run available meaningful tests; disclose missing tests or skipped checks.
4. Validate Docker Compose configuration and build when relevant and authorized.
5. Verify command and event compatibility with Discord.js v14.
6. Confirm no secrets or unrelated changes were introduced.
7. Summarize changes, validation results, limitations and any manual steps required.

Never claim a check succeeded unless it was actually executed successfully.

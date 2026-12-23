![Artiline: deliver AI artifacts to your clients with one link that never changes](docs/img/cover.png)

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<p align="center">
  <a href="https://github.com/aurora33labs/artiline/actions/workflows/ci.yml"><img src="https://github.com/aurora33labs/artiline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-FSL--1.1--ALv2-blue.svg" alt="License: FSL-1.1-ALv2"></a>
</p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support us on Ko-fi" height="36"></a></p>

# Artiline

Deliver what you make with AI (HTML pages, Markdown documents, code) to your clients with a link that stays the same when you publish a new version. Clients open it in the browser and comment, with no account needed.

![How it works: create, share, review and update on the same link](docs/img/how-it-works.png)

## Install it with a prompt

Paste this into an AI agent that can run commands on your computer (Claude Code, Codex, Gemini CLI…):

```text
Install Artiline on my computer by following https://github.com/aurora33labs/artiline/blob/main/INSTALL.md step by step. Tell me what each command does before you run it, don't show my secrets in the chat, and when you finish open the app and help me create the first account.
```

## Install it by hand

You need [Docker](https://docs.docker.com/get-docker/), [Node.js](https://nodejs.org) 22 and [pnpm](https://pnpm.io/installation).

```bash
git clone https://github.com/aurora33labs/artiline.git && cd artiline
pnpm install
docker compose up -d --wait                      # PostgreSQL
cp .env.example .env.local
echo "AUTH_SECRET=$(openssl rand -base64 32)" >> .env.local
pnpm db:migrate
pnpm dev
```

Open <http://localhost:1355> and create the first account. For a real server, follow [docs/self-hosting.md](docs/self-hosting.md).

## What you can do

- **Publish versions** and go back to an earlier one, always on the same link.
- **Ask for a review** before a new version goes live.
- **Receive comments and reactions** right on the delivery.
- **Know when it was opened** with view counts and an activity log.
- **Organize clients** in separate workspaces, with invitations.
- **Connect it** with webhooks, oEmbed and MCP.
- **Edit with AI**, if you add an OpenRouter key.

![Who can open each artifact: internal, internal with password, public and public with password](docs/img/visibility.png)

## Connect your AI

Artiline has an MCP server, so Claude can create artifacts, publish versions and look them up. Open **Settings → MCP**, create a token and follow the instructions on that page. For Claude Code:

```bash
claude mcp add artiline --transport http "http://localhost:1355/api/mcp" --header "Authorization: Bearer artl_YOUR_TOKEN"
```

## Documentation

| I want to… | Read |
|---|---|
| Install it with an agent | [INSTALL.md](INSTALL.md) |
| Publish it on a server, set up email or compare editions | [Self-hosting](docs/self-hosting.md) |
| Understand the code and its commands | [Architecture](docs/architecture.md) · [Contributing](CONTRIBUTING.md) |
| Report a vulnerability | [SECURITY.md](SECURITY.md) |

## Support the project

If Artiline is useful to you, [buy us a coffee on Ko-fi](https://ko-fi.com/aurora33). It helps us keep the free edition going.

## License

[FSL-1.1-ALv2](LICENSE) © [Aurora33](https://aurora33.org). Self-hosting is free. You can't offer Artiline as a competing commercial service; two years after its release, each version becomes [Apache 2.0](LICENSE-APACHE-2.0). Some advanced features need a paid license: see the [editions](docs/self-hosting.md#editions).

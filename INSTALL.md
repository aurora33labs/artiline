# Installing Artiline: a guide for AI agents

Written for an AI agent that can run shell commands. People can follow it too.

**Goal:** Artiline running at `http://localhost:1355` with its own PostgreSQL, and the first account created by the user.

To publish it on a server, do this first and then follow [docs/self-hosting.md](docs/self-hosting.md).

## Rules for the agent

1. Talk to the user in their language and say in one sentence what each command does before running it.
2. Never print `.env.local`, tokens or passwords in the chat. The user types their own password in the browser.
3. Never run `docker compose down -v` or delete the `artiline_artiline_pg` volume: it holds the database.
4. If port 5432 or 1355 is in use, don't stop the other program. Change the port as explained below.
5. Check every step before going on.

## 1. Check the requirements

```bash
docker info --format '{{.ServerVersion}}'
node --version   # 22 recommended
pnpm --version
git --version
```

Offer to install what is missing: [Docker](https://docs.docker.com/get-docker/), [Node.js](https://nodejs.org), [pnpm](https://pnpm.io/installation).

## 2. Download it

```bash
git clone https://github.com/aurora33labs/artiline.git
cd artiline
pnpm install
```

If the folder already exists, go into it and keep its `.env.local`.

## 3. Start the database

```bash
docker compose up -d --wait
```

**Port 5432 is busy?** Create `docker-compose.override.yml` with another port, and use the same one in `DATABASE_URL` in the next step:

```yaml
services:
  postgres:
    ports: !override
      - "127.0.0.1:5433:5432"
```

**Check:** the command ends with the `artiline-postgres` container healthy.

## 4. Configure it

Only if `.env.local` doesn't exist yet:

```bash
cp .env.example .env.local
echo "AUTH_SECRET=$(openssl rand -base64 32)" >> .env.local
```

The example already points to the database from step 3. Email, file storage and AI editing are optional:

| Without… | What happens |
|---|---|
| `RESEND_API_KEY` | Sign-in links and invitations are printed in the terminal instead of emailed |
| `R2_*` | PNG export is off |
| `OPENROUTER_API_KEY` | AI editing is off |

## 5. Create the tables and start it

```bash
pnpm db:migrate
pnpm dev
```

`pnpm dev` keeps running. Start it in the background or in a separate terminal, so that it doesn't stop with your session.

**Check:** `curl -fsS -o /dev/null http://localhost:1355` works. The first page can take a few seconds.

## 6. Create the first account

Ask the user to open <http://localhost:1355> and fill in the first-run form. That account owns the instance.

## 7. Connect their AI (optional)

1. The user opens **Settings → MCP** and creates a token.
2. They run this in their own terminal, with their token:

   ```bash
   claude mcp add artiline --transport http "http://localhost:1355/api/mcp" --header "Authorization: Bearer artl_YOUR_TOKEN"
   ```

The same page has instructions for Claude Desktop.

## 8. Tell the user

- Artiline is at <http://localhost:1355>.
- To start it next time, in the `artiline` folder: `docker compose up -d --wait && pnpm dev`. To stop it: `Ctrl+C` and `docker compose stop`.
- Links to `localhost` only work on this computer. To send them to clients, it has to be on a server.

## Update

```bash
git pull && pnpm install && pnpm db:migrate
```

Then start it again.

## Troubleshooting

| Problem | What to do |
|---|---|
| `MissingSecret` | `AUTH_SECRET` is empty in `.env.local`: repeat step 4. |
| `ECONNREFUSED` or `password authentication failed` | `DATABASE_URL` doesn't match the port or user of `docker-compose.yml`. |
| `ERR_PNPM_IGNORED_BUILDS` | Update pnpm to the current version and run `pnpm install` again. |
| The sign-in link doesn't arrive | Without `RESEND_API_KEY` it is printed in the terminal where Artiline runs. |

![Artiline: entrega artifacts de IA a tus clientes con un enlace que nunca cambia](docs/img/cover.es.png)

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center">
  <a href="https://github.com/aurora33labs/artiline/actions/workflows/ci.yml"><img src="https://github.com/aurora33labs/artiline/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-FSL--1.1--ALv2-blue.svg" alt="Licencia: FSL-1.1-ALv2"></a>
</p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyanos en Ko-fi" height="36"></a></p>

# Artiline

Entrega a tus clientes lo que haces con IA (páginas HTML, documentos Markdown, código) con un enlace que no cambia cuando publicas una versión nueva. Tus clientes lo abren en el navegador y comentan, sin crear una cuenta.

![Cómo funciona: crea, comparte, revisa y actualiza en el mismo enlace](docs/img/how-it-works.es.png)

## Instálalo con un prompt

Pega esto en un agente de IA que pueda ejecutar comandos en tu computadora (Claude Code, Codex, Gemini CLI…):

```text
Instala Artiline en mi computadora siguiendo paso a paso https://github.com/aurora33labs/artiline/blob/main/INSTALL.md. Dime qué hace cada comando antes de ejecutarlo, no muestres mis secretos en el chat y, al terminar, abre la app y ayúdame a crear la primera cuenta. Háblame en español.
```

## Instálalo a mano

Necesitas [Docker](https://docs.docker.com/get-docker/), [Node.js](https://nodejs.org) 22 y [pnpm](https://pnpm.io/installation).

```bash
git clone https://github.com/aurora33labs/artiline.git && cd artiline
pnpm install
docker compose up -d --wait                      # PostgreSQL
cp .env.example .env.local
echo "AUTH_SECRET=$(openssl rand -base64 32)" >> .env.local
pnpm db:migrate
pnpm dev
```

Abre <http://localhost:1355> y crea la primera cuenta. Para un servidor real, sigue [docs/self-hosting.md](docs/self-hosting.md) (en inglés).

## Qué puedes hacer

- **Publicar versiones** y volver a una anterior, siempre en el mismo enlace.
- **Pedir una revisión** antes de que salga una versión nueva.
- **Recibir comentarios y reacciones** directo en la entrega.
- **Saber cuándo se abrió**, con conteo de vistas y registro de actividad.
- **Organizar clientes** en workspaces separados, con invitaciones.
- **Conectarlo** con webhooks, oEmbed y MCP.
- **Editar con IA**, si agregas una clave de OpenRouter.

![Quién puede abrir cada artifact: interno, interno con contraseña, público y público con contraseña](docs/img/visibility.es.png)

## Conecta tu IA

Artiline incluye un servidor MCP: Claude puede crear artifacts, publicar versiones y consultarlos. Abre **Ajustes → MCP**, crea un token y sigue las instrucciones de esa página. Para Claude Code:

```bash
claude mcp add artiline --transport http "http://localhost:1355/api/mcp" --header "Authorization: Bearer artl_TU_TOKEN"
```

## Documentación

Las guías están en inglés.

| Quiero… | Leer |
|---|---|
| Instalarlo con un agente | [INSTALL.md](INSTALL.md) |
| Publicarlo en un servidor, configurar el correo o comparar ediciones | [Self-hosting](docs/self-hosting.md) |
| Entender el código y sus comandos | [Arquitectura](docs/architecture.md) · [Contribuir](CONTRIBUTING.md) |
| Reportar una vulnerabilidad | [SECURITY.md](SECURITY.md) |

## Apoya el proyecto

Si Artiline te sirve, [invítanos un café en Ko-fi](https://ko-fi.com/aurora33). Nos ayuda a mantener la edición gratuita.

## Licencia

[FSL-1.1-ALv2](LICENSE) © [Aurora33](https://aurora33.org). Usarlo en tu propio servidor es gratis. No puedes ofrecer Artiline como un servicio comercial que compita; dos años después de publicarse, cada versión pasa a [Apache 2.0](LICENSE-APACHE-2.0). Algunas funciones avanzadas necesitan una licencia de pago: consulta las [ediciones](docs/self-hosting.md#editions).

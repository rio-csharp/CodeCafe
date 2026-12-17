# CodeCafe

> **Archived.** This project is no longer maintained. It stays here as a public archive.
> Active development continues in [SharpNote](https://github.com/rio-csharp/SharpNote).

CodeCafe is a web notebook and knowledge base. You write and organize notes in a browser,
and AI agents can work with the same notes through MCP.

## Features

- **Notebooks and pages** — group pages into notebooks, nest pages, and edit with autosave.
- **Block editor** — insert, move, and change content in small blocks.
- **Page history** — every change is kept as a revision, so you can view old versions.
- **Search** — full-text search across your notebooks.
- **Trash** — deleted notebooks go to the trash and can be restored.
- **AI chat** — ask questions about a notebook in a chat panel.
- **MCP** — let AI clients read and change your notebooks with your token.
- **Accounts** — email and password sign-in.
- **Themes and language** — light and dark themes, and an English/Chinese interface.

## Stack

- Backend: ASP.NET Core (C#), PostgreSQL
- Frontend: React (TypeScript)

## Deployment

Deployment uses GitHub Actions and Helm. See `docs/deployment.md` for details.

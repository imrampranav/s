# OpenShelf

A static, RaveBSD-inspired legal book and audiobook indexer with a built-in Admin Panel for managing open-access libraries and exporting updates for GitHub & Vercel.

## Features
- Unified **Book libraries** directory on Discover
- Merged search across public legal APIs (Open Library, Project Gutenberg) with index-link fallbacks and Google `site:` search
- Local **Shelf**, **Stats**, and **Settings** (stored in `localStorage`)
- **Admin Panel** to add, edit, pause, or delete libraries and export `sources.json` or a baked `index.html`

## Deploy to GitHub & Vercel
1. Create a new GitHub repository and add `index.html`, `sources.json`, `.gitignore`, and `README.md`.
2. Push to `main`.
3. Import the repository in **Vercel** (zero build command required; static output).

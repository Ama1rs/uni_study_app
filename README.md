# Uni Study App

A local-first desktop study workspace built with Tauri, React, and TypeScript — courses, notes, knowledge graphs, focus tools, and local AI in one place.

## Screenshots

| Course lectures & YouTube playlists | Theme & appearance customization |
| :---: | :---: |
| [<img src="https://github.com/user-attachments/assets/b833fb91-93e9-4dc6-a61c-81ec3fa50f93" alt="Course lecture library with YouTube videos" width="100%" />](https://github.com/user-attachments/assets/b833fb91-93e9-4dc6-a61c-81ec3fa50f93) | [<img src="https://github.com/user-attachments/assets/ea61a671-6d71-4896-8a89-3218183850f9" alt="Appearance settings with color picker" width="100%" />](https://github.com/user-attachments/assets/ea61a671-6d71-4896-8a89-3218183850f9) |

| Focus mode | Academic performance |
| :---: | :---: |
| [<img src="https://github.com/user-attachments/assets/5daae914-a557-4118-a208-8b55b9ed4f08" alt="Focus mode timer" width="100%" />](https://github.com/user-attachments/assets/5daae914-a557-4118-a208-8b55b9ed4f08) | [<img src="https://github.com/user-attachments/assets/cd5a796a-e005-4762-ac03-54fd07604947" alt="Academic performance and GPA overview" width="100%" />](https://github.com/user-attachments/assets/cd5a796a-e005-4762-ac03-54fd07604947) |

## Features

- **Courses & grades** — semester-based subject repository, GPA tracking and grade projections, YouTube lecture playlists
- **Study tools** — markdown notes, interactive knowledge graph, 3D flashcard dealer mode, EPUB reader, focus timer, planner, and tasks
- **Local AI** — Ollama and direct GGUF (LLaMA.cpp) inference for chat, documents, presentations, and flashcards
- **Finance** — expense tracking, budgets, savings goals, and asset portfolio
- **Personalization** — multi-profile SQLite databases, customizable themes, and guided onboarding

## Tech Stack

| Frontend | Backend |
| :--- | :--- |
| React 19, TypeScript, Vite, Tailwind CSS, Framer Motion, React Three Fiber | Tauri (Rust), SQLite, Tokio, LLaMA.cpp / Ollama |

## Getting Started

**Prerequisites:** Node.js 18+, Rust and Cargo, and the [Tauri CLI](https://v2.tauri.app/start/) (`npm install -g @tauri-apps/cli`).

```bash
git clone https://github.com/Ama1rs/uni_study_app.git
cd uni_study_app
npm install

npm run tauri:dev    # Start the desktop app in development
npm run tauri:build  # Build for production
```

For web-only development: `npm run dev`, `npm run build`, `npm run preview`.

## Project Structure

- `src/` — React frontend (`features/`, `pages/`, `components/`, `contexts/`, `lib/`, `bindings/`)
- `src-tauri/` — Rust backend, SQLite migrations (`migrations/`), generated TypeScript bindings (`bindings/`)
- `docs/` — optimization and security notes

## Docs

- [Optimization & security implementation plan](docs/optimization.md)
- [Additional optimization opportunities](docs/optimization_v2.md)
- [AI components](AI_COMPONENTS_README.md)

## Contributing

Issues and pull requests are welcome at [github.com/Ama1rs/uni_study_app](https://github.com/Ama1rs/uni_study_app).

**Recommended IDE:** VS Code with the [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) and [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) extensions.

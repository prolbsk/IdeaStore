# IdeaStore — Made by BIT

A minimalist, local-first personal notes and idea management web app built for people who constantly get new ideas and want a clean, private place to capture, refine, and act on them whenever they're ready.

**Live App:** [https://prolbsk.github.io/IdeaStore/](https://prolbsk.github.io/IdeaStore/)

## Why IdeaStore?

Great ideas show up at random moments—and disappear just as fast when scattered across messy apps. IdeaStore strips away bloated project-management clutter and organizes everything around two simple states:

- **Fresh Ideas** — New, unfinished, or actively developing thoughts.
- **Implemented Ideas** — Completed or used ideas, safely preserved without ever deleting them.

Move any idea between **Fresh** and **Implemented** in one click while keeping all content, images, tags, and history intact.

## Features

- **Minimalist Monochrome Interface** — Pure black-and-white design with Light and Dark mode, collapsible sidebar, and Grid/List views.
- **Markdown Editor** — Write, Split, and Preview modes with formatting toolbar, clickable checklists, tables, code blocks, undo/redo, live word/character counts, and one-click copy or `.md`/`.txt` export.
- **Standalone Lists** — Create checklists, bullet lists, and numbered lists, reorder items, and convert any list into a Fresh Idea.
- **Local Image & Link Attachments** — Upload, drag-and-drop, or paste images from your clipboard directly into notes with full-screen lightbox preview.
- **Organization & Instant Search** — Custom folders, tags, favorites, recently edited, custom ordering, Trash recovery, and instant global search (`Ctrl/Cmd + K`).
- **Private & Local-First** — Each account stores its own data inside a dedicated browser **IndexedDB** database (via Dexie.js) with zero cloud servers, zero tracking, and optional full JSON backup/restore.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl / Cmd + N` | Create a new Fresh Idea |
| `Ctrl / Cmd + K` | Instant global search |
| `Ctrl / Cmd + S` | Manual save |
| `Ctrl / Cmd + Shift + C` | Copy active idea |
| `Esc` | Close modals or image preview |

## Privacy & Storage Note

All notes, lists, folders, and images are stored locally inside your browser's IndexedDB and never leave your device. Because storage is local to your browser and device, clearing browser site data will erase saved content—use **Settings → Download Complete JSON Backup** whenever you want a portable safety copy.

---

Made by **BIT**

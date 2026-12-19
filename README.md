# Mirage Editor
![status](https://img.shields.io/badge/status-alpha-orange) ![platform](https://img.shields.io/badge/platform-macOS-lightgrey)

<img width="2880" height="1800" alt="Mirage Editor Interface" src="https://github.com/user-attachments/assets/0c53751c-4475-4de9-8997-93a6dad7d627" />

<p align="center"><b>Your research workflow in one window.</b></p>

## Why Mirage?

Mirage is a unified research environment. Instead of context-switching between a notes app, a web browser, a PDF reader, a terminal, and a task manager, you get all of them orchestrated within a single window. A typical research session might look like this:

> Read a research paper in a native PDF view, drop a precision anchor on an exact diagram on page 4, quote the finding in your Markdown note in the adjacent pane, run an AI CLI in the floating terminal, track the task in the status bar, and keep a translucent note floating across your macOS Spaces.

Your work is stored as plain files in a folder you control. Notes are standard Markdown, diagrams and drawings are vector SVG, and workspace settings are JSON. There are no proprietary databases and zero vendor lock-in.

## Highlights

| Feature | Description |
| :--- | :--- |
| **Precision PDF Anchors** | Pin citations to exact spatial coordinates on PDF pages; citing notes across your workspace update automatically if you move the pin. |
| **Integrated Browser** | Sandboxed Chromium web tabs with full history restoration, search engine choice, YouTube video controls, ad blocking, and incognito mode. |
| **Floating Terminal** | An 8-direction resizable pseudo-terminal (`node-pty` + `xterm.js`) with tabs and focus mode that stays alive in the background. |
| **Split-Pane Workspace** | Flexible binary split layout supporting notes, web pages, and PDFs side-by-side with intuitive drag-and-drop tab docking. |
| **Live Preview Editor** | CodeMirror 6 editor with in-place rendering of headings, checkboxes, tables, images, KaTeX math, and interactive YAML properties cards. |
| **VaporNote Companion** | A translucent, floating multi-tab companion window that can float inside the app or travel across all macOS Spaces. |
| **Goals Graph & Agenda** | Directed acyclic graph (DAG) of goals and subtasks, an hourly agenda calendar with drag-to-reschedule, and background iCloud Calendar (CalDAV) sync. |
| **AI Planner & Daily Anchors** | Negotiate daily execution DAGs with your favorite LLM, manage recurring daily habits, and automate completed task archiving. |
| **Per-Note Encryption** | Client-side AES-256-GCM encryption for sensitive `.mdenc` notes; plaintext is held strictly in memory and never touches disk. |
| **AirSketch Tablet Pad** | Low-latency stylus sketchpad for iPad and tablets with palm rejection and shape tools; syncs live into vector SVGs in your notes. |
| **Extensible Ecosystem** | Zero-build local extensions with hot reload, a right-sidebar AI Workbench with rollback history, and a verified community catalog. |

## Feature Tour

### Notes & Editor
- **Live Preview & Source Modes (`Cmd+E`)**: Seamless in-place Markdown rendering powered by CodeMirror 6. Toggle instantly to raw source view whenever needed.
- **Interactive Checklist Workflow**: Checkboxes (`- [ ]`) support automatic completion dates (`✅ YYYY-MM-DD`) and active note provenance link stamping (`[[SourceNote]]`).
- **Interactive Tables & Properties**:
  - Visual table widget with cell editing, column alignment cycling, row/column addition and deletion, and raw Markdown toggle.
  - Interactive YAML Properties card for frontmatter metadata, supporting list pills, inline key renaming, and one-click URL launching.
- **Math & Syntax Highlighting**: In-place KaTeX rendering for inline (`$...$`) and block (`$$...$$`) math, plus syntax highlighting and copy buttons across dozens of programming languages.
- **Fast Navigation**:
  - **Quick Switcher (`Cmd+O`)**: Fast fuzzy file search with custom prefix rules (e.g. scoping to specific folders), alias matching, and recent history ranking.
  - **Heading Switcher (`Cmd+Shift+H`)**: Jump directly to any heading level in the active note.
  - **Global Workspace Search (`Cmd+Shift+F`)**: Multi-threaded worker search supporting exact phrases, regex (`.*`), tag queries, and path filters.
- **Safe Linking & Disambiguation**: Bidirectional `[[wikilinks]]` with negative caching for fast lookups. When creating notes that share a name with existing files, Mirage automatically path-qualifies references across the workspace to eliminate broken backlinks.

### Built-in Web Viewer
- **Multi-Tab Research Browsing**: Browse documentation and papers alongside your notes without switching apps.
- **Keyboard-First Navigation**: `Cmd+L` focuses the address bar, `Cmd+[` and `Cmd+]` navigate history, `Cmd+R` reloads, and `Cmd+Shift+S` opens a smart web search prompt.
- **Session Restorability**: Reopening closed tabs (`Cmd+Shift+T`) restores complete back/forward navigation stacks.
- **Configurable Engines**: Search via Google, DuckDuckGo, Bing, Brave, Ecosia, Kagi, or a custom query URL.
- **Enhancements**:
  - Built-in network ad blocker and automated YouTube sponsor/ad fast-forwarding.
  - Video playback speed hotkeys (`D`/`S` speed adjustment, `R` reset, `H` hide player overlays, `F` in-window fullscreen).
  - Domain bypass rules allowing specific websites (like Google Docs or Figma) to intercept native keyboard shortcuts.
  - Website Shortcuts: Pin frequently visited websites directly into the Command Palette or assign them custom hotkeys.
  - Dedicated popups for external OAuth and single sign-on flows.

### Precision PDF Anchors
- **Spatial Coordinate Citations**: Pin exact citations to PDF pages: `[[paper.pdf#p=4&pt=350,620|Paper, p. 4]]`.
- **Citing Drawer**: A slide-out panel lists every note across your workspace citing the PDF, grouped by page with context snippets.
- **Interactive Relocation**: Hold `Cmd` and drag an anchor pin to a new position on the page—every note citing that pin across your workspace updates its link coordinates automatically.
- **Reading Comfort**: Smooth element-anchored zoom, selectable text layer, link annotation support, in-document search (`Cmd+F`), and a chalkboard dark mode (`Alt+D`).

### Floating Terminal
- **Native PTY Integration**: Powered by `node-pty` and `xterm.js`, providing full shell fidelity (Zsh, Bash, PowerShell).
- **Multi-Tab Architecture**: Open multiple terminal tabs, drag-and-drop to reorder, double-click to rename, and run background processes or AI agents uninterrupted.
- **Focus Mode & Resizing**: 8-directional edge resizing, quick recentering, and an ambient focus mode with backdrop blur.

### VaporNote
- **Floating Companion Window**: A companion window (`Alt+M` to minimize, `Alt+F` for fullscreen) hosting multiple tabs for Markdown notes, web pages, PDFs, and images.
- **macOS Spaces Integration**: Choose between an in-app floating window or an OS-wide panel that stays always-on-top across all your virtual desktops and external applications.
- **Live Sync**: Markdown edits in VaporNote sync bi-directionally in real time with the main workspace and disk.

### Planning & Tasks
- **Goals Graph (`Cmd+Shift+G`)**: A physics-based directed acyclic graph (DAG) mapping high-level goals, projects, and subtasks with priority coloring (`#high`, `#medium`, `#low`), cycle prevention, and expandable depth frontiers.
- **Agenda Calendar (`Cmd+Shift+A`)**:
  - Week and month views with an active "now" line indicator and drag-to-reschedule hourly time slots.
  - Direct iCloud Calendar sync via CalDAV with calendar color coding and multi-calendar filtering.
  - Support for recurring tasks (`RRULE`), time notifications, and overdue task alerts.
- **Task Board & List (`Cmd+Shift+L`)**: Kanban columns grouped by priority and a virtualized task checklist.
- **Task Archiver**: Automatically extracts completed task trees and appends them to monthly archive files (`(Archive) YYYY-MM.md`) while preserving note headings.
- **AI Planner Sidebar**:
  - Negotiate daily priorities with an AI assistant via prompt bundling and one-click clipboard apply.
  - Visual DAG execution queue highlighting unblocked tasks ready to work on.
  - Deterministic Daily Anchors: Template-driven daily habit spawning, automatic roll-over, and archiving.
  - Active task tracking pinned to the status bar.

### Spaces & Security
- **Spaces (`Cmd+Shift+P`)**: Organize distinct workflows (e.g. *Default*, *Research*, *Client Work*) into virtual workspaces, each remembering its own split layout, active tabs, and history.
- **Encrypted Notes (`.mdenc`)**: AES-256-GCM encryption with PBKDF2 key derivation (210,000 iterations). Plaintext is held strictly in memory during an active session and is re-encrypted before touching disk.

### AirSketch
- **Live Drawing Canvas**: Draw on an iPad or tablet with Apple Pencil support, pressure sensitivity, palm rejection, vector shapes, lasso selection, and zoom.
- **Instant Note Sync**: Drawings save as vector `.svg` files in your workspace and automatically update live inside note image embeds.

### Extending Mirage
Mirage extensions are zero-build **CommonJS** modules that execute directly in Node/Electron with full access to the public `AppContext` API (`mirage.d.ts`).

- **Local Extensions**: Create personal extensions in `.mirage-editor/extensions/local/<id>/` containing a `manifest.json`, `main.js`, and optional `styles.css`. Changes hot-reload instantly without restarting the app.
- **Community Catalog**: Browse, search (SQLite FTS5), and install verified extensions from the central community repository (`VenturaNotes/mirage-editor-extensions`) with SHA-256 hash enforcement.
- **AI Security Audits**: Inspect any community extension before installing using an integrated Gemini-powered security audit that checks for exfiltration, network requests, or unauthorized disk access.
- **Fork to Local**: Fork any community extension into your `local/` directory with a single click, allowing you to freely modify its code without risk of upstream updates overwriting your changes.
- **Extension Workbench**: A dedicated right-sidebar tool to:
  - Bundle extension files with SDK documentation into LLM prompts for ChatGPT, Claude, or Google AI Studio.
  - Apply clipboard patch blocks (`<<<< SEARCH / ==== / >>>> END`) directly with syntax validation.
  - Maintain automatic snapshot history with visual diffs and one-click rollbacks.
  - Publish extensions to GitHub with automated SemVer recommendation, release asset generation, and pull request dispatch.

## Essential Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Cmd+P` | Command Palette (MRU command history) |
| `Cmd+O` | Quick Switcher (open note or search by prefix) |
| `Cmd+Shift+F` | Global Workspace Search |
| `Cmd+Shift+H` | Heading Switcher (jump to section in active note) |
| `Cmd+E` | Toggle Editor Mode (Live Preview / Source) |
| `Cmd+T` | Open New Tab (Home Launchpad) |
| `Cmd+W` | Close Active Tab |
| `Cmd+Shift+T` | Reopen Closed Tab (restores web/file history) |
| `Cmd+Opt+←` / `Cmd+Opt+→` | Previous / Next Tab |
| `Cmd+[` / `Cmd+]` | Navigate Back / Forward in Tab History |
| `Cmd+L` | Focus Web Address Bar |
| `Cmd+Shift+S` | Smart Web Search |
| `Cmd+F` | Find in Document / Page |
| `Alt+M` | Minimize / Restore VaporNote |
| `Alt+F` | Toggle VaporNote Fullscreen |
| `Alt+D` | Toggle PDF Chalkboard Dark Mode |
| `Cmd+Shift+G` | Open Goals Graph |
| `Cmd+Shift+A` | Open Agenda Calendar |
| `Cmd+Shift+L` | Open Task Board & List View |
| `Cmd+Shift+P` | Switch Workspace Space |
| `Cmd+\` | Toggle Left Sidebar |
| `Cmd+Shift+\` | Toggle Right Sidebar (Extensions Workbench & AI Planner) |
| `Cmd+,` | Open Settings |

*Note: On Windows and Linux, `Cmd` corresponds to `Ctrl` (and `Opt` corresponds to `Alt`). Every keybinding can be rebound in **Settings → Hotkeys**.*

## Architecture

Mirage isolates heavy web rendering, complex PDF layout engines, and native terminal sessions from the main UI thread by assigning each a dedicated Electron `WebContentsView`, orchestrated by the main process.

```
┌────────────────────────────────────────────────────────────────────────┐
│                         ELECTRON MAIN PROCESS                          │
│   Window Management · PTY Processes · CalDAV Sync · Native Menus/IPC   │
└─────────┬───────────────┬──────────────────────┬───────────────┬───────┘
          │               │                      │               │
┌─────────▼─────┐ ┌───────▼────────┐ ┌───────────▼─────────┐ ┌───▼───────┐
│ Main Renderer │ │ Overlay Stages │ │ Workspace Views     │ │ VaporNote │
│ · Workspace   │ │ · Modals       │ │ · Sandboxed WebViews│ │ Stage     │
│ · Cache       │ │ · Toasts       │ │ · PDF.js Renderers  │ │ · Web &   │
│ · CodeMirror 6│ │                │ │   (Independent      │ │   PDF     │
│ · Extensions  │ │                │ │    Processes)       │ │   Views   │
└───────────────┘ └────────────────┘ └─────────────────────┘ └───────────┘
```

### Engineering Principles

- **Zero-DOM WebViews**: Web and PDF tabs run as native `WebContentsView`s. When tabs close, their underlying processes are destroyed immediately, returning memory to the OS.
- **Input & Keyboard Router**: The main process coordinates focus between CodeMirror, web views, PDF viewports, and floating stages to ensure hotkeys like `Cmd+W` or navigation chords trigger reliably regardless of which surface is focused.
- **O(1) Metadata Resolution**: Fast exact-path and basename indexes resolve wikilinks instantly. Missing links use negative caching to avoid redundant filesystem checks.
- **Atomic File Operations**: Workspace configuration and state updates are written through temporary files and atomic renames to prevent corruption during unexpected shutdowns.
- **Collision Auto-Disambiguation**: Creating a note that shares a basename with another file triggers automatic link rewriting across citing documents to guarantee reference integrity.
- **Non-Blocking Indexing**: Two-phase stat scanning and asynchronous chunking keep memory overhead low and prevent UI stutter during initial workspace indexing.
- **Layout-Aware Input Normalization**: Keyboard handling resolves physical scan codes against software layout maps (e.g. Dvorak, Colemak, AZERTY) so custom shortcuts remain consistent.

## Installation

1. Download the latest release from the [Releases](../../releases) page.
2. Drag **Mirage Editor** to your Applications folder.
3. *Note on macOS Gatekeeper*: Mirage is currently in early alpha. If macOS flags the app upon first launch, right-click the app icon and select **Open**, or navigate to **System Settings → Privacy & Security** and click **Open Anyway**.
4. Select or create an empty directory to serve as your workspace. Mirage will initialize a `.mirage-editor/` folder inside it for workspace configuration and extensions.

## Mirage Cloud (Coming Soon)

Mirage Editor's desktop workstation remains **100% local-first and free forever**. 

I am actively developing **Mirage Cloud**, an optional edge backend powered by Cloudflare infrastructure (Workers, SQLite Durable Objects, D1, and R2) offering:
- **Zero-Knowledge End-to-End Encrypted Sync** across devices.
- **Real-Time Collaboration** on shared folders and documents.
- **AirSketch Anywhere Relay** for drawing over cellular or external Wi-Fi networks.
- **One-Click Static Publishing** to edge-hosted custom domains.

## Built With

- **Shell**: [Electron](https://www.electronjs.org/)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **Editor**: [CodeMirror 6](https://codemirror.net/)
- **Terminal**: [node-pty](https://github.com/microsoft/node-pty) & [xterm.js](https://xtermjs.org/)
- **PDF Engine**: [PDF.js](https://mozilla.github.io/pdf.js/)
- **Typography & Math**: [KaTeX](https://katex.org/)
- **Filesystem**: [chokidar](https://github.com/paulmillr/chokidar)
- **Bundler & Testing**: [esbuild](https://esbuild.github.io/) & [Vitest](https://vitest.dev/)

## Status & Contributing

Mirage Editor is in **alpha**. Core features are robust and releases ship frequently. Bug reports, feature suggestions, and questions are welcome via [GitHub Issues](../../issues).

The community extension repository is hosted separately at [VenturaNotes/mirage-editor-extensions](https://github.com/VenturaNotes/mirage-editor-extensions).

## Author

Mirage Editor is designed and engineered by **Julian Ventura**.

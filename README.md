<p align="center">
  <img src="assets/header-8bit.gif" alt="Štěpán Beneš — Tech Optimist · Prague · Humans + AI" width="100%" />
</p>

# Hi, I'm Štěpán 👋

**Technology optimist, lifelong learner, editor and builder from Prague.**

I believe in the future, in lifelong learning, and in our ability to adapt. After 15 years in media I pivoted into IT — first through the Engeto Data Academy, and then at [42 Prague](https://42prague.com), where I am still active today in the **Advanced Curriculum** (systems, functional programming, math, and AI). I currently work as a **functional stream lead at Škoda Auto** and as editor of the magazine *Můžeš*.

I am fascinated by AI and the intersection of technology and people. As a person with a disability, I see every single day how much technology can genuinely help humans — and that optimism drives most of what I build in my own time.

## What I build

Most of my recent work lives in private repositories, because these are personal and family tools.

### 🪶 Light… — a family of lightweight macOS apps

The goal was to build lightweight versions of everyday apps — containing **only the features I actually need**, structured so that **AI agents can work with them too**. They live in a monorepo of small, focused apps sharing one visual identity. Some are written natively in Swift/AppKit or SwiftUI, others in Electron; several Electron apps are moving to a shared Swift + system WebKit shell that cuts bundle size dramatically (LightText: 250 MB → 1.4 MB; LightTable: 284 MB → 3.5 MB).

| App | What it does |
| --- | --- |
| **LightText** | Text editor with Czech/English/German spell-checking, opens and saves Word `.docx`, reads `.doc`/`.odt`/`.rtf` with built-in converters, tracked changes and comments compatible with Word (Electron + Tiptap, native shell). |
| **LightTable** | Spreadsheet with 420+ formulas in Czech, `.xlsx` read/write, charts, conditional formatting, filters, drop-down lists (Electron + HyperFormula, native shell). |
| **LightSolver** | Calculating notebook in the spirit of Soulver: free text with per-line results, percentages and VAT, CNB currency conversion, units, dates, mortgage/savings, menu-bar quick window, macOS Services, receipt totals via Vision OCR (Electron, native shell pilot). |
| **LightPDF** | Digital PDF signing (PAdES-B-T with qualified timestamp, LTV), signatures from macOS Keychain or smart cards, AcroForm filling with profile suggestions (Swift/AppKit + PDFKit). |
| **LightPhoto** | Photo culling and editing straight from a folder: XMP sidecars, local Vision check for similar/blurry/closed-eye shots, 19 film looks, `.cube` LUTs, curves, non-destructive edits (Swift/AppKit, Core Image). |
| **LightClip** | 0.5 MB toolbar after selecting text: copy, translate, dictionary, read aloud, word count (Swift/AppKit). |
| **LightMail** | Multi-account mail client built around one decision per message, with an optional AI assistant that summarises, drafts and sorts, and never sends anything on its own (Swift/SwiftUI, beta). |
| **LightCode** | Notebook for experiments and step-by-step algorithm visualisation; moving to the web as the *Laboratoř* module of my study portal (Electron prototype). |

### 🧩 Self-hosted portals with MCP, built for AI agents

The goal was to build a cohesive, comprehensive platform where **humans and AI agents work together** side by side. It is a monorepo of personal and family web portals, mostly Python (FastAPI, Jinja2, HTMX, SQLite) plus SvelteKit, deployed with Docker and Coolify, with a calm, functional UI design inspired by **Braun and Dieter Rams**. Each portal exposes an **MCP server** so a small team of AI assistants can work inside them with scoped roles and permissions:

- a personal portal for directions, projects, tasks and health habits
- a home document archive with OCR and full-text search that reads invoice payment QR codes and warns when a supplier's bank account changes
- finance, family and learning portals (study notes, a code lab replaying Python/C/OCaml step by step, daily language lessons with FSRS spaced repetition)
- a reading portal
- a central gate for passkey sign-in (OpenID Connect), people, and scoped bot tokens
- VPS and backup monitoring with alerts

They share a core for accounts, MCP, history, nightly encrypted backups, and design. Bots hand work to each other through the portals and log actions in a shared history; items needing a human decision are flagged for review, and paying, deleting, and sending anything outside always stay with the human.

### 📰 Production portal for the magazine *Můžeš*

An internal tool for the magazine I edit: issue planning, a 68-page drag-and-drop flatplan, authors' texts with versions and diffs, proofreading rounds, annotated layout PDFs for the designer, honoraria export, print distribution, and an editorial MCP assistant with full activity logging.

### 🚋 Malý řidič · Praha — a driving game for kids

A 2D top-down browser game: drive Prague tram 12, bus 177, metro line B, and two night lines on real OpenStreetMap tracks, streets and stops, with custom Web Audio vehicle sound, synthetic stop announcements, and real-time Prague day/night and seasons.

## Foundations: 42 Prague & data

**Systems & C/C++**  
[`42__libft`](https://github.com/birkofcz/42__libft) · [`42__ft_printf`](https://github.com/birkofcz/42__ft_printf) · [`42__get_next_line`](https://github.com/birkofcz/42__get_next_line) · [`42__minitalk`](https://github.com/birkofcz/42__minitalk) · [`42__push_swap`](https://github.com/birkofcz/42__push_swap) · [`42__Philosophers`](https://github.com/birkofcz/42__Philosophers) · [`42__CPP`](https://github.com/birkofcz/42__CPP) · [`42__minishell`](https://github.com/birkofcz/42__minishell) · [`42__fractol`](https://github.com/birkofcz/42__fractol) · [`42__miniRT`](https://github.com/birkofcz/42__miniRT)

**Web & infrastructure**  
[`42__webserv`](https://github.com/birkofcz/42__webserv) · [`42__Inception`](https://github.com/birkofcz/42__Inception) · [`red_tetris_42`](https://github.com/John21-dev/red_tetris_42) · [`ft_transcendence`](https://github.com/tomkajanek/ft_transcendence)

**Assembly & security basics**  
[`42_libasm`](https://github.com/birkofcz/42_libasm) · [`42_snowcrash`](https://github.com/birkofcz/42_snowcrash) · [`42_rainfall`](https://github.com/birkofcz/42_rainfall)

**Data & ML**  
Engeto Data Academy (SQL, Python) · [`ffarkas_ft_linear_regression`](https://github.com/birkofcz/ffarkas_ft_linear_regression)

## Tools I work with

Python · Swift · JavaScript / Electron · C / C++ · FastAPI · SQLite · SvelteKit · Docker & Coolify · MCP · Git & GitHub

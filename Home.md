# Berry AI Studio — Official Wiki & User Guide

Welcome to the definitive user documentation and knowledge base for **Berry AI Studio** (`v0.3.0`).

Berry AI Studio is an open-source, local-first asset manager and prompt workbench engineered specifically for generative AI creators, prompt engineers, and visual design studios. Built on **Tauri v2**, **Rust**, and **Vue 3**, it handles libraries ranging from a few hundred artworks to 500,000+ files with sub-millisecond query latency, zero cloud dependency, and comprehensive generation metadata extraction.

---

## 🧭 Navigation & Table of Contents

### [Chapter 1: Getting Started & Fundamentals](Installation)
- **[Installation & System Requirements](Installation)**: Hardware prerequisites, Windows setup/portable options, macOS Universal & Apple Silicon builds, Linux AppImage/deb, and the First-Run Onboarding Wizard.
- **[Workspace & UI Anatomy](Workspace-Layout)**: Detailed breakdown of the frameless window, application menu bar, 3-pane layout (Sidebar, Gallery, Inspector), Status Bar, and floating Batch Action Bar.
- **[Keyboard Shortcuts Cheatsheet](Keyboard-Shortcuts)**: Global shortcuts, selection anchors, blind star-rating, quick inspection, and navigation hotkeys.

### [Chapter 2: Library Management & Browsing](Folder-Modes-and-Import)
- **[Importing Media & Folder Modes](Folder-Modes-and-Import)**: Comparing Mode A (External Link), Mode B (Managed Vault), and Mode C (AIGC Pipeline with debounced watch & delayed recycling). Supported image (PNG, WebP, JPEG) and video (MP4, WebM) formats.
- **[Gallery Modes & Display Options](Gallery-Views)**: Mastering Uniform Grid (with 130px–360px zoom), Masonry Waterfall (uncropped aspect ratios), Table View, and Visual Similarity match view. Card badges and NSFW privacy blur.
- **[Organization, Ratings & Tags](Organization-and-Tags)**: 10-star rating scale, favorites, custom albums, 8-color tag taxonomy, batch drag-and-drop, and batch action toolbar.
- **[Video & Motion Media Support](Video-Support)**: AnimateDiff, Wan2.1, HunyuanVideo, and SVD playback; frame stepping, loop/speed HUD, and embedded video workflow inspection.

### [Chapter 3: Discovery, Search & Analytics](Search-and-Filtering)
- **[Search Syntax & Visual Filtering](Search-and-Filtering)**: Advanced key-value query language (`prompt:`, `neg:`, `model:`, `cfg:>=7`, `steps:20..40`), numeric ranges, and the slide-out Filter Drawer.
- **[AIGC Metadata & Prompt Inspection](Metadata-and-Prompts)**: Lossless parsing for AUTOMATIC1111, ComfyUI, NovelAI, Fooocus, InvokeAI; tokenized interactive prompt chips, and raw execution graphs.
- **[Prompt Analytics & Insights](Prompt-Insights)**: Library-wide token frequency distributions, positive/negative prompt rankings, and correlation with user ratings.

### [Chapter 4: Intelligent Curation & AI Engines](Stacks-and-Bursts)
- **[Image Stacks, Bursts & Comparison](Stacks-and-Bursts)**: Automatic burst clustering (Jaccard prompt similarity + time windows), poker-deck stack cards, hero covers, safe stack flattening, Cull Drafts tool, and Side-by-Side (`C`) compare mode.
- **[AI Semantic Search & Auto-Tagging](AI-Semantic-and-Tagger)**: Local ONNX CLIP/SigLIP text-to-image natural language queries, image-to-image visual nearest neighbors, and WD14 Danbooru anime auto-tagging.
- **[Checkpoint Models & LoRA Library](Models-and-LoRAs)**: Automatic checkpoint cataloging, A1111 `cache.json` hash resolution, Civitai reverse lookup, LoRA trigger word manager, and 1-click prompt injection.
- **[Generation Tool Interoperability](Generation-Interop)**: Direct API communication with ComfyUI (`/prompt`) and AUTOMATIC1111 (`/sdapi/v1/txt2img`), with live connection health checking.

### [Chapter 5: Export, Cloud Backup & Collaboration](Export-and-Web-Showcase)
- **[Batch Export, Transcoding & Web Showcase](Export-and-Web-Showcase)**: Multi-threaded Rayon transcoding, 4-tier privacy metadata sanitization, dynamic filename templating, ZIP archives, and self-contained interactive single-file HTML showcase generation.
- **[Cloud Snapshot Backup & Media Mirroring](Cloud-Backup-and-Sync)**: Hot SQLite `VACUUM INTO` snapshots to AWS S3, Cloudflare R2, MinIO, WebDAV, or local NAS; incremental delta sync with ETag/SHA-256 detection and bandwidth throttling.
- **[Multi-Database Team Studio](Team-Collaboration)**: Scaling beyond SQLite to shared MySQL 8.0+ or PostgreSQL 14+ servers; cross-platform storage root mapping (normalizing Windows drive letters to macOS/Linux paths), optimistic concurrency control, and client-side NVMe thumbnail caching.

### [Chapter 6: System Reference & Maintenance](Settings-Reference)
- **[Comprehensive Settings Reference](Settings-Reference)**: Complete parameter guide across all 8 preferences tabs.
- **[Database & Cache Maintenance](Database-Maintenance)**: SQLite WAL compaction (`VACUUM`), database backup/restoration, thumbnail cache budget (LRU eviction), and queue diagnostics.
- **[Updates & Lifecycle](Updating)**: In-app auto-updater, data preservation guarantees across versions, and manual release upgrades.
- **[Privacy & Security Architecture](Privacy-and-Security)**: 100% offline-first model, zero telemetry, local AI inference isolation, and AGPL-3.0 licensing.
- **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)**: Solutions to common issues, performance optimization tips, and frequently asked questions.
- **[Product Glossary](Glossary)**: Authoritative definitions for product domain terms (Hero, Ingestion Pipeline, Jaccard similarity, Keyset cursor, OCC, Poker-deck card, etc.).

---

## ⚡ Quick Start Shortcuts

| Action | Windows / Linux | macOS |
| :--- | :--- | :--- |
| **Open Lightbox (Quick Look)** | `Space` / `Enter` | `Space` / `Return` |
| **Side-by-Side Compare** | `C` | `C` |
| **Group into Stack** | `Ctrl + G` | `Cmd + G` |
| **Ungroup Stack** | `Ctrl + Shift + G` | `Cmd + Shift + G` |
| **Set as Stack Hero** | `Alt + S` | `Option + S` |
| **Rate Selected 1–5 Stars** | `1` – `5` (`0` to clear) | `1` – `5` (`0` to clear) |
| **Toggle Favorite** | `F` | `F` |
| **Focus Search Bar** | `/` or `Ctrl + F` | `/` or `Cmd + F` |
| **Toggle Inspector Pane** | `I` | `I` |
| **Toggle Sidebar** | `B` | `B` |
| **Open Preferences** | `Ctrl + ,` | `Cmd + ,` |

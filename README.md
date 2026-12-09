# BattleChasers‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-16a34a?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-0369a1?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-dc2626?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0284c7?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

*Your ultimate companion for mastering the BattleChasers tabletop experience.*

---

## Overview

The **BattleChasers‑Planner** repository hosts a fully‑featured, open‑source planning tool designed specifically for the *BattleChasers* tabletop role‑playing game. Whether you are a Game Master (GM) orchestrating epic story arcs, a player fine‑tuning a character sheet, or a community contributor extending the system, this repository provides a clean, modular, and extensible codebase that streamlines the most common planning tasks while preserving the rich narrative flavor that makes *BattleChasers* unique.

Built with modern JavaScript/TypeScript, React, and a Node.js backend, the application runs locally in a browser, stores data securely in JSON files or an optional SQLite database, and offers a responsive UI that adapts to both desktop and tablet environments. The project follows the **Clean Architecture** principles, separating concerns between UI, domain logic, and data persistence, which makes it approachable for newcomers and robust enough for advanced customisation.

All contributions are welcomed under the permissive MIT license. The repository includes comprehensive documentation, a suite of unit and integration tests, and a set of example data files that illustrate typical use‑cases such as campaign scheduling, encounter balancing, and character progression tracking.

---

## Key Features

- **Campaign Dashboard** – Visual overview of ongoing campaigns, including timeline view, session notes, and quick‑access links to related resources.
- **Encounter Builder** – Drag‑and‑drop interface for constructing encounters, with automatic difficulty rating based on party level, monster stats, and environmental modifiers.
- **Character Sheet Manager** – Interactive character sheets that support custom attributes, equipment tracking, experience point calculators, and automatic validation against the official rule set.
- **Narrative Timeline** – Chronological timeline that lets GMs plot story beats, plot twists, and NPC arcs, complete with colour‑coded tags and export‑to‑PDF functionality.
- **Resource Library** – Centralised repository for assets such as maps, tokens, handouts, and audio cues, with metadata tagging and search capabilities.
- **Export & Import** – One‑click export of campaigns, characters, or encounters to portable JSON files; import wizard validates data integrity before merging.
- **Multi‑User Collaboration (Optional)** – When paired with the optional WebSocket server, multiple users can edit the same campaign in real‑time, with conflict resolution and change‑history tracking.
- **Extensible Plugin System** – Well‑documented API allowing developers to add new rule modules, custom UI widgets, or third‑party integrations (e.g., virtual tabletops).
- **Thematic UI Themes** – Pre‑built dark and light themes that match the *BattleChasers* aesthetic, plus a theme‑builder for community‑generated skins.
- **Automated Testing Suite** – 200+ unit tests and 50+ integration tests covering core logic, UI components, and data persistence layers, executed via CI on each pull request.

---

## Configuration

### Prerequisites

| Requirement | Minimum Version | Why it matters |
|-------------|----------------|----------------|
| **Node.js** | 18.x LTS | Provides the runtime for both development and production builds. |
| **npm** or **yarn** | 9.x | Package manager used to install dependencies and run scripts. |
| **Git** | 2.30+ | Required for cloning the repository and contributing changes. |
| **SQLite** *(optional)* | 3.35+ | Enables the optional persistent database backend. |

> **Note:** The application can operate entirely with file‑based JSON storage, so SQLite is not mandatory unless you need concurrent multi‑user access.

### Installing the Project

```bash
# Clone the repository
git clone https://github.com/your‑org/BattleChasers-Planner.git
cd BattleChasers-Planner

# Install dependencies (choose npm or yarn)
npm ci # or: yarn install --frozen-lockfile
```

### Environment Variables

Create a `.env` file in the root directory. The following variables are recognised:

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Port on which the development server runs. | `3000` |
| `DATA_DIR` | Path to the folder where JSON data files are stored. | `./data` |
| `USE_SQLITE` | Set to `true` to enable SQLite persistence. | `false` |
| `SQLITE_PATH` | File path for the SQLite database (if enabled). | `./db/bcplanner.sqlite` |
| `ENABLE_WEBSOCKETS` | Toggle real‑time collaboration server. | `false` |
| `LOG_LEVEL` | Logging verbosity (`error`, `warn`, `info`, `debug`). | `info` |

After creating the file, you can start the application with:

```bash
npm run dev # starts the hot‑reloading dev server
# or
npm start # runs the production build
```

### Build Options

The project supports several build targets:

| Script | Purpose |
|--------|---------|
| `npm run build` | Generates a production‑ready bundle in `dist/`. |
| `npm run lint` | Runs ESLint with the configured rule set. |
| `npm run test` | Executes the full test suite using Jest. |
| `npm run format` | Formats code with Prettier. |
| `npm run docs` | Generates API documentation via TypeDoc. |

---

## Usage Steps

Below is a typical workflow for a GM preparing a new campaign. The same steps apply, with minor variations, for players managing characters or designers creating plugins.

### 1. Initialise a New Campaign

1. Launch the application (`npm run dev`).
2. Click **“Create Campaign”** on the dashboard.
3. Provide a **Campaign Name**, **Setting Description**, and optionally upload a **cover image**.
4. Choose a **starting date** – this seeds the internal calendar and influences encounter scaling.

The system automatically generates a unique identifier (`campaignId`) and creates a folder under `DATA_DIR/campaigns/<campaignId>/` containing a base JSON skeleton.

### 2. Populate the Narrative Timeline

1. Navigate to **Timeline** from the left‑hand menu.
2. Click **“Add Event”**, then fill out:
 - **Title** – short descriptor (e.g., “The Fallen Tower”).
 - **Date** – relative to the campaign start (e.g., “Day 3”).
 - **Tags** – colour‑coded labels such as `#plot`, `#combat`, `#mystery`.
 - **Notes** – rich‑text field for GM commentary, NPC motivations, or secret clues.
3. Drag events to reorder them, or nest them under larger arcs using the **“Group”** feature.

The timeline view supports **zoom levels** (days, weeks, months) and can be exported as a PDF for offline reference.

### 3. Build Encounters

1. Open **Encounter Builder** from the campaign menu.
2. Click **“New Encounter”**, give it a name, and set the **target difficulty** (Easy, Medium, Hard, Deadly).
3. Search the **Monster Catalog** (pre‑populated with core rulebook creatures) and drag desired monsters onto the encounter canvas.
4. Adjust **quantity**, **position**, and **environmental modifiers** (e.g., “Fog reduces visibility”).
5. The system instantly recalculates the **Encounter XP**, **CR average**, and **Difficulty Rating**, highlighting any imbalance.

You can save the encounter as a template for reuse across multiple sessions or share it via the **Export** button.

### 4. Manage Player Characters

1. Go to **Characters** and click **“Add Character”**.
2. Choose **“Import from JSON”** to bring in existing sheets, or start from **“Blank Template”**.
3. Fill out the sections: **Attributes**, **Skills**, **Feats**, **Equipment**, and **Background**.
4. The **Live Calculator** updates **HP**, **Armor Class**, and **Spell Slots** as you modify values, ensuring compliance with the official rules.

Character sheets can be printed directly or exported to PDF for easy distribution at the gaming table.

### 5. Run a Session

1. Open the **Session View** for the current date.
2. Pull the relevant **Timeline events**, **Encounter**, and **Character sheets** onto the screen.
3. Use the **Integrated Dice Roller** (clickable dice icons) to resolve actions without leaving the interface.
4. Record **Session Notes** in real time; these are automatically linked to the underlying timeline event for future reference.

When the session ends, click **“Finalize Session”**. The system archives the notes, updates character XP, and optionally pushes a **summary email** to registered players (SMTP settings configurable in `.env`).

### 6. Back‑up and Share

- **Manual Export**: Use the **Export All** button on the campaign page to download a single ZIP containing all JSON data, images, and PDFs.
- **Automatic Back‑ups**: Enable the `BACKUP_CRON` environment variable (cron expression) to schedule periodic snapshots stored in `DATA_DIR/backups/`.

---

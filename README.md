# Rootelo

Automated multi-league Elo leaderboard, match chronicles, and network stats for competitive *Root*.

👉 **[View the Live Website](https://tricholome.github.io/rootelo)**

## 🛠️ How it Works
Rootelo is a custom static site generator built with Python:
1. **Extraction**: Fetches match results from external league APIs (e.g., Root Digital League, The Root Database).
2. **Processing**: Computes multi-player Elo ratings, assigns tiers, extracts head-to-head relations, and runs community detection (*Homelands*) using `pandas` and `networkx`.
3. **Rendering**: Injects processed data into Jinja2 HTML templates to generate a static multi-league website and exports public JSON APIs.

## 📂 Project Structure

### ⚙️ Core Engine (`/src`)
* `src/main.py`: Primary pipeline orchestrator for daily updates, multi-league builds (`--all` or `--league <slug>`), and site rendering.
* `src/engine.py`: Shared backend logic (API fetchers, `PlayerRegistry`, Elo computation, K-factors, qualification rules, and relations).
* `src/renderer.py`: Frontend data formatters, Jinja2 `SiteRenderer`, and static JSON API exporter.
* `src/archive.py`: Utility script executed at season end to process, freeze, and export historical season archives.
* `src/frog.py`: Community detection module powering the *Homelands* network snapshots and constellations.
* `src/analytics.py`: Experimental analytics script (WIP).

### 📊 Data (`/data`)
* **`/data/config`**: Global site configuration (`config.json`) and page metadata/descriptions (`pages_content.json`).
* **`/data/<league>`**: League-specific configuration (`league.json`), player mappings (`players.json`), and immutable historical datasets (`/archives`).

### 🎨 Frontend, Assets & API
* **`/templates`**: Modular Jinja2 HTML templates extending `base.html`.
* **`/static`**: Global stylesheet (`style.css`) and frontend interactivity (`script.js`).
* **`/assets`**: Media assets organized into `/icons`, `/images`, `/items` and `/meta`.
* **`/api/<league>/elo.json`**: Public static JSON endpoints generated for external integrations (bots, databases).

### 🤖 Automation & Workflows (`/.github/workflows`)
The deployment pipeline is fully automated via GitHub Actions:
* `production.yml` (*Deploy • Production*): Daily production build and GitHub Pages deployment, triggered by an external cron job or manual dispatch.
* `preview.yml` (*Deploy • Preview*): Deploys preview builds to `rootelo-dev` or `rootelo-test` mirrors.
* `archive.yml` (*Data • Archive Season*): Manual workflow to process and freeze new historical season archives.
* `analytics.yml` (*Data • Analytics*): Manual/disabled workflow reserved for future analytics.

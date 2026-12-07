# WordPress themes and plugins

### Custom themes and plugins I built for high-traffic content sites

---

I build WordPress themes and plugins from scratch for the content sites I work on, in place of third-party themes and stacks of plugins. I design them and decide how they work, and the code is written with AI coding tools under my direction. Each one is written for a specific job: fast pages, clean editorial layouts, and features the sites actually need.

Docs and screenshots only.

| Project | Type | What it is |
|---|---|---|
| [LF Edit](#lf-edit) | Theme | Editorial magazine theme with built-in commerce and engagement blocks |
| [Puzzle Desk](#puzzle-desk) | Plugin | Keeps daily puzzle answer articles up to date on its own |
| [More themes](#more-themes) | Themes | Typography-first, pet and food themes built on the same base |

---

## LF Edit

**A lightweight editorial theme built for readability, speed and long reading sessions.**

![LF Edit homepage](./assets/theme-home.jpg)

### What it does

- **Editorial homepage.** A lead story with side columns and section rows, built on a line-based layout with no page builder.
- **Reading experience.** A narrow text column, large serif headlines, a soft colour wash behind each article title, and a sticky header with Share and Save.
- **Dark mode** and a **saved articles** page.
- **"More" bar.** A scrolling row of related articles under the navigation on every post.
- **Self-hosted fonts.** Serif, sans and display faces served from the theme, with an icon font subset down to the icons used.

![Article page](./assets/theme-article.jpg)

### Built-in blocks

Features that would normally need separate plugins ship inside the theme as native blocks:

| Block | What it does |
|---|---|
| Product showcase | A product card with photo, name, store, price and a tracked shop button |
| Product slider | A swipeable row of products inside an article |
| Related reads | An in-article card linking to another post, placed at section breaks |
| Quiz | Multiple-choice questions with reveal and scoring |
| Personality quiz | Weighted answers that lead to a result card |
| Reveal and flip cards | Tap-to-reveal answers for jokes, riddles and trivia |
| Event reads | A hub block that groups articles around a date or event |
| Game boost | Extra engagement pieces for gaming articles |

<img src="./assets/theme-product-card.jpg" alt="Product showcase block" width="420" />

### How it is built

- Plain PHP templates, one main stylesheet and a handful of small scripts. No page builder and no front-end framework.
- Blocks are registered in the theme and rendered on the server.
- A theme manifest lists every block and its fields. My [AI content system](https://github.com/cmd-naveen/ai-content-agents) reads that manifest, so it can only produce layouts the theme supports.
- Requires WordPress 6.0 and PHP 7.4 or later.

---

## Puzzle Desk

**A plugin that fetches daily word puzzles, stores them, and keeps each game's answers article fresh without anyone touching it.**

| Today's hive | Stats at a glance |
|---|---|
| ![Spelling Bee hive rendered by the plugin](./assets/puzzle-hive.jpg) | ![Stats block rendered by the plugin](./assets/puzzle-glance.jpg) |

### The problem

Daily answer pages rank well but go stale every 24 hours. Updating a dozen of them by hand each morning, at each puzzle's own release time, does not scale.

### What it does

- **12 games:** Spelling Bee, Wordle, Connections, Strands, Quordle, the Crossword family (Mini and Midi), Pips, Contexto, Betweenle and the GeoGuessr Daily Challenge.
- **One permanent URL per game.** The address never changes. The title, content, SEO meta and modified date update each day.
- **Runs at each puzzle's release time**, in that game's own timezone.
- **Spoiler-safe by default.** Hints come first and answers stay blurred until the reader taps them.
- **Purges the page cache** after every update so readers and search engines get today's page.

### How it is built

```mermaid
flowchart LR
    A[Scheduler] --> B[Fetch]
    B --> C[Extract]
    C --> D[Validate]
    D -- fails --> G[Alert, nothing published]
    D -- passes --> E[Store]
    E --> F[Render block, update title and SEO]
    F --> H[Purge cache]
```

- **One contract for every game.** Each game is a module that implements the same interface: fetch, extract, validate, compute stats and render. Adding a game means adding a folder.
- **Validation before publishing.** Every puzzle is checked against the game's own rules, and one that fails is not published.
- **Server-rendered block.** Each game outputs a native WordPress block with its own template and stylesheet, plus compatibility styles for the themes it runs on.
- **Operations built in:** an admin dashboard with per-game status and logs, manual entry as a fallback, alerts on failure, WP-CLI commands and a REST endpoint.
- **Template tokens** let editors write the title and intro once with placeholders for the date, word count and other daily values.
- Requires WordPress 6.0 and PHP 7.4 or later.

---

## More themes

The same approach, tuned for different kinds of sites:

- **LiteBox.** A typography-first magazine theme: big type, minimal imagery, a single-pixel line system and a per-category accent colour.
- **PetBox.** A theme for pet content.
- **LF Food.** A theme for food and recipe content.

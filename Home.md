# Jakarta Migration Plugin — Quick Start Guide

A practical, step‑by‑step guide for the **Jakarta Migration** IntelliJ plugin.

> **Goal:** Move your Java EE / `javax.*` project to Jakarta EE / `jakarta.*` with less guesswork.

---

## What the plugin does

The plugin scans your project and shows you:

- **Migration risk** — a simple score and estimate of how big the move is.
- **Dependencies** — which libraries already have Jakarta versions and which are blockers.
- **Migration strategies** — compare Big Bang, Incremental, Strangler Fig, and more.
- **Source‑level issues** *(Premium)* — `javax.*` imports, annotations, config files, and server setups.
- **Automated refactoring** *(Premium)* — run OpenRewrite recipes to convert code automatically.
- **Reports & AI tools** *(Premium)* — generate migration reports and use JetBrains AI Assistant.

The free tier covers dependency analysis, risk scoring, and migration strategy guidance. Premium adds the advanced scans, refactoring, reports, and AI integration.

---

## Installation

1. Open **IntelliJ IDEA 2023.3 or newer**.
2. Go to **Settings / Preferences → Plugins → Marketplace**.
3. Search for **“Jakarta Migration”** and click **Install**.
4. Restart the IDE when prompted.

> **Offline install:** Download the JAR from the [releases page](https://github.com/adrianmikula/JakartaMigrationMCP/releases), then use **Settings → Plugins → Install from Disk**.

---

## First run

### Open the tool window

- **View → Tool Windows → Jakarta Migration**, or
- **Tools → Jakarta Migration → Analyze Readiness**, or
- Use the shortcut **Ctrl+Shift+J** (Windows/Linux) / **Cmd+Shift+J** (macOS).

### Run the analysis

1. Make sure your Maven or Gradle project is fully loaded.
2. Click **▶ Analyze Project** in the toolbar.
3. Wait a few seconds while the plugin reads your build files and checks Maven Central.

The first analysis focuses on **dependencies and overall risk**. Advanced source scans are available from the **Source Scans** tab *(Premium)*.

---

## Reading the results

### Dashboard tab

The dashboard gives you the big picture:

- **Risk score** — 0 (easy) to 100 (hard).
- **Estimated effort** — rough time estimate based on dependency complexity.
- **Summary cards** — total dependencies, Jakarta‑ready ones, blockers, and dependencies with no Jakarta version.

### Dependencies tab

A table of every dependency the plugin found:

| Status | Meaning |
|--------|---------|
| **Compatible** | Already Jakarta‑ready. |
| **Needs Upgrade** | A Jakarta version exists; you can upgrade. |
| **No Jakarta Version** | No published Jakarta artifact was found. |
| **Safe** | Not affected by the namespace change. |

Click any row to see the recommended version and a quick explanation.

### Dependency Graph tab

A visual map of how modules depend on each other. Colours show Jakarta compatibility at a glance.

### Migration Strategy tab

Compares six common migration approaches side‑by‑side:

- **Big Bang** — migrate everything at once.
- **Incremental** — migrate module by module.
- **Parallel** — run old and new stacks side by side.
- **Strangler Fig** — gradually replace old parts.
- **Microservices** — split while migrating.
- **Hybrid** — mix strategies based on risk.

Each card shows estimated time, risk level, and pros/cons to help you pick a plan.

---

## Typical workflow

1. **Analyze** the project from the Dashboard.
2. **Review** the Dependencies tab for blockers.
3. **Check** the Dependency Graph for tightly‑coupled modules.
4. **Choose** a Migration Strategy that fits your timeline and risk appetite.
5. *(Premium)* **Run source scans** on the Source Scans tab to find `javax.*` code.
6. *(Premium)* **Apply OpenRewrite recipes** on the Refactor tab to convert code automatically.
7. **Re‑run the analysis** to confirm the risk score has dropped.

---

## Premium features

Premium unlocks deeper analysis and automation. Free users can try most premium actions with a monthly credit pool.

| Feature | What it does |
|---------|--------------|
| **Source Scans** | Find `javax.*` imports, annotations (JPA, Bean Validation, CDI, JAX‑RS, etc.), `persistence.xml`, `web.xml`, and server configs. |
| **Refactor** | Run 100+ OpenRewrite recipes to convert code automatically. Changes are tracked in the History tab. |
| **Reports** | Export a migration readiness report. |
| **AI / MCP** | Ask JetBrains AI Assistant to analyze readiness, estimate impact, or suggest recipes. |

To upgrade, click any **Upgrade** button in the tool window.

---

## Privacy and feedback

The plugin can collect **anonymous usage metrics** and **error reports** to help improve it. Both are optional and controlled from the **Help** tab.

To request features or report bugs, use the links on the **Help** tab or open an issue on [GitHub](https://github.com/adrianmikula/jakarta-migration/issues).

---

## Tips & troubleshooting

| Problem | Try this |
|---------|----------|
| Analysis is empty / stuck | Make sure Maven/Gradle has finished syncing and reload the project. |
| “No Jakarta Version” for a dependency | The artifact may not have a published Jakarta release, or it may be bundled in a larger artifact. Check the project’s migration notes. |
| Refactoring fails | Ensure the project compiles before running recipes. Review the recipe preview first. |
| Out of credits | Wait for the next monthly reset or upgrade to Premium. |

---

## FAQ

**Q: Does the plugin modify my source code automatically?**
A: No — code changes only happen when you explicitly run a recipe on the **Refactor** tab. You can preview and undo changes.

**Q: Can I use the plugin with Gradle Kotlin DSL?**
A: Yes. The plugin parses both Maven `pom.xml` and Gradle build files, including Kotlin DSL scripts.

**Q: Does it support application servers like WildFly or Tomcat?**
A: Dependency scanning works for all projects. Application‑server specific detection is a Premium feature.

---

*Last updated: August 2026*

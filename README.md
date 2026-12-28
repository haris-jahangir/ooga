# Ooga

Draw software diagrams and plan a project in one browser tab. Ooga runs from a single HTML file, with no account, server or build step required.

[Open Ooga](https://haris-jahangir.github.io/ooga/) · [Download the offline app](https://github.com/haris-jahangir/ooga/releases/latest/download/Ooga.html) · [Release notes](https://github.com/haris-jahangir/ooga/releases/latest)

![Ooga showing the work breakdown structure for a water tank controller](docs/work-breakdown.png)

## Try it in a minute

1. Open the **Smart Water Tank Controller** example from **My projects**.
2. Choose **Work breakdown**, select **Tank device**, then click **+ Child**.
3. Name the new work package and click **Add**. Use **Tidy up** to straighten branches and align boxes.
4. Choose **Export → Current diagram** to save an SVG, or **Whole project** to keep an editable JSON backup.

To start from scratch, select **New project** in the sidebar.

## What's inside

- **Design** — Class, sequence, data flow and architecture diagrams.
- **Software quality** — Test cases and control flow diagrams.
- **Project planning** — Work breakdown structures, Gantt charts, RACI matrices and a risk register.

Double-click a shape to edit it. Drag a connector to bend it, drag an endpoint to reconnect it, or move its label separately. In a sequence diagram, drag a message vertically to reorder it. Use Ctrl+Z and Ctrl+Y to undo and redo changes in the current view.

## Saving and privacy

Ooga saves projects in the current browser's local storage. The hosted site and a downloaded copy have separate storage. Clearing site data can erase your work.

To move between devices or copies, use **Export → Whole project** and then **My projects → Import project**. Worksheets also export as CSV. SVG and CSV exports are snapshots.

**Ask tutor** runs local checks. You can copy a review prompt into an AI chat yourself. Check the prompt for sensitive project details before sharing it.

## Run and contribute

Download `Ooga.html` from [Releases](https://github.com/haris-jahangir/ooga/releases) and open it in a modern browser. For development, clone the repository and open `index.html`. The interface, styles and application logic are in that file.

Before opening a pull request, test the affected tools, reload to check persistence, and try a JSON export and import. For visual changes, include a screenshot with sample data. [Report a bug](https://github.com/haris-jahangir/ooga/issues) with your browser, reproduction steps and expected result.

## Ownership and license

Copyright © 2026 Ooga contributors. Ooga is released under the [MIT License](LICENSE). Keep the copyright and permission notices with copies or substantial portions of the software.

[Lucide](https://lucide.dev/) icons and the included Feather-derived artwork retain their respective ISC and MIT notices in `index.html`.

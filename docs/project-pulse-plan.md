# Project Pulse implementation plan

## Summary

Build Mona’s Project Pulse as a small, static dashboard for contributors. It should make each project’s name, owner, status, recent activity, priority or risk, and short summary easy to scan in responsive project cards. The existing brief calls for plain HTML, CSS, and JSON; no framework or build system is present or needed.

## Ordered implementation phases

### 1. Agree on the shared UI, data, and runtime contracts

**Owner:** Orchestrator, with input from Designer and Coder.

- Use the brief’s top-level `projects` array. Define each project’s required `name`, `owner`, `status`, `recentActivity`, and `priority` fields; include a concise `summary` so the requested contributor-friendly context is visible.
- Agree on status and priority labels, the card content order, and stable HTML/CSS hooks (including `.dashboard` and `.project-card`) before implementation. This lets the separate files integrate without agents editing each other’s work.
- Confirm the launch approach: serve the `app/` directory over HTTP and open `index.html`, rather than opening the page as `file://` or exposing a directory listing. The existing dev-container image is expected to provide Python 3; verify the Codespaces launch behavior before settling the exact URL/open action.

### 2. Implement the independent files in parallel

Once Phase 1 has fixed the contracts, these assignments have non-overlapping file scopes and can run concurrently:

| Agent | Assigned file(s) | Responsibility |
| --- | --- | --- |
| **Designer** | `app/styles.css` | Create the polished visual system: responsive card grid, readable hierarchy and spacing, clear status and priority treatments, contrast, keyboard-visible focus states, and reduced-motion-friendly behavior. Include the agreed `.dashboard` and `.project-card` hooks, rounded cards, and subtle shadows. |
| **Coder** | `app/project-data.json` | Supply a small, realistic sample set using the agreed schema and valid, contributor-friendly content. Keep labels consistent with the UI contract. |
| **Coder** | `.vscode/launch.json` | Add the **Run Project Pulse Dashboard** launch configuration. Use `${workspaceFolder}/app` as its working directory, serve that directory over HTTP, and open `index.html` (not a directory listing). Keep the file strict JSON and avoid introducing dependencies unless the expected Codespaces runtime proves insufficient. |
| **Coder** | `app/index.html` | Build semantic page structure and project-card rendering, link `styles.css`, and load `project-data.json`. Render every agreed field and provide useful loading, empty, and error states. Use the agreed CSS hooks rather than duplicating presentation rules inline. |

These are separate files, so they may be authored concurrently **after** the shared contract is agreed. The Orchestrator should share the data field names and class names with every assignee first. The launch configuration can also be prepared in this phase because its paths are fixed; confirm its behavior during integrated validation.

### 3. Integrate and validate sequentially

**Owner:** Orchestrator coordinates; Coder fixes implementation issues in assigned files and Designer handles styling issues in `app/styles.css`.

After all four files exist, run the checks below against the integrated app. Resolve schema, selector, or launch mismatches before handoff; avoid concurrent edits to the same file during fixes.

## Dependencies and parallel-versus-sequential decisions

- **Sequential prerequisite:** Phase 1 must settle the JSON field names, status/priority labels, and HTML/CSS hooks before parallel implementation. Otherwise, separately authored markup, styling, and data can disagree.
- **Parallel work:** After that contract is shared, Designer can implement `app/styles.css` while Coder creates `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; these have distinct file ownership. The page depends on the agreed contract, not on another agent editing its files.
- **Sequential integration:** Validate only after all assignments are complete. If an integration fix changes the shared contract, notify all affected agents and serialize edits to the affected file.
- **Runtime dependency:** `app/index.html` fetches JSON, so it must be tested from the configured HTTP server rather than opened directly from disk. `.vscode/launch.json` must serve from `app/` and navigate to `index.html`.
- **Repository fit:** The app directory and `.vscode/tasks.json` already exist, but the dashboard files and `.vscode/launch.json` do not. There is no app package manifest or test framework; keep the solution static and use available browser/command-line checks. Do not modify `.vscode/tasks.json` as part of this plan.

## Validation expectations

1. Confirm all four assigned files exist and that `app/index.html` links `styles.css` and references `project-data.json`.
2. Parse both `app/project-data.json` and `.vscode/launch.json` as strict JSON. Check that the data has a top-level `projects` array and each sample project supplies `name`, `owner`, `status`, `recentActivity`, `priority`, and the display summary.
3. Check that the page renders project cards with status, recent activity, priority, and summary; verify `.dashboard` and `.project-card` hooks align with the stylesheet. Confirm the layout remains readable at narrow and wide viewport widths, and that status/priority meaning is not conveyed by color alone.
4. Start **Run Project Pulse Dashboard** in Codespaces/VS Code. Verify its working directory is `${workspaceFolder}/app`, it serves over HTTP, and it opens `index.html` rather than a directory listing. Inspect the browser console and network panel for failed JSON/CSS loads.
5. Exercise the loading, empty-project, and fetch-failure states. Confirm the page remains understandable and reports a useful recovery hint if the JSON cannot be loaded.
6. Use the repository’s Step 3 workflow as an acceptance checklist: it checks for the four files, required content and CSS hooks, valid JSON, and the launch name and `index.html` target. These automated checks complement, but do not replace, a real launch and responsive/accessibility review.

## Assumptions and edge cases

- Sample project data is illustrative because the brief supplies no real project roster, status vocabulary, or owners. Do not imply it is live or connected to a project API.
- The brief’s required schema omits a summary field even though its user goal asks for a short contributor-friendly summary. Add `summary` as an optional extra field in the sample data and render it; preserve all required fields.
- Status and priority values may vary or be missing in future edits. Prefer readable fallback labels/styles and avoid relying on one fixed set of values for safe rendering.
- Handle an empty `projects` array, malformed/unavailable JSON, and slow loading without leaving a blank dashboard. Keep project-provided text as text rather than injecting it as HTML.
- Data loading via `fetch` requires HTTP. If Python 3 or the chosen VS Code launch mechanism is unavailable in the Codespaces image, resolve that runtime choice with the Orchestrator before adding tools or expanding file scope.
- Ensure responsive cards do not overflow, keyboard focus is visible, text and badges have sufficient contrast, and the status/priority distinction remains perceivable without color.

## Open questions

- Which real sample project names, owners, and status/priority vocabulary should Mona’s team use? Use clearly illustrative sample content unless supplied later.
- Does the target Codespaces VS Code runtime support the selected built-in HTTP-server/browser-open launch flow as expected? Confirm in Phase 3; the plan intentionally avoids assuming an unlisted extension or changing the existing task file.

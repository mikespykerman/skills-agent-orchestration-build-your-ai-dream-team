# Project Pulse implementation plan

## Goal

Build a lightweight static dashboard that helps contributors scan active projects, owners, status, recent activity, priority or risk, and a short summary. Use the existing `app/` directory and the repository's Copilot CLI agent workflow; do not introduce a build system or unnecessary dependencies.

## File ownership

| File | Owner | Scope |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page structure, link `styles.css`, load `project-data.json`, and render a visible card for each project. Include the exact page title “Project Pulse”; show project name, owner, status, recent activity, priority, and a concise contributor-friendly summary. Use the shared `.dashboard` and `.project-card` hooks. |
| `app/styles.css` | Designer | Define the visual hierarchy, typography, spacing, responsive card layout, clear status badges and priority treatment, and accessible focus/contrast states. Style the agreed HTML hooks, including `.dashboard` and `.project-card`; use polished details such as rounded corners and shadows without obscuring readability. |
| `app/project-data.json` | Coder | Supply representative, deterministic sample data under a top-level `projects` array. Every project object must include `name`, `owner`, `status`, `recentActivity`, and `priority`, plus the short summary shown in the UI. |
| `.vscode/launch.json` | Coder | Add strict JSON with a **Run Project Pulse Dashboard** configuration. Serve from `${workspaceFolder}/app` using `python3 -m http.server 5500`, and configure `serverReadyAction` with a pattern that captures the port from Python's `Serving HTTP on ... port <port>` output and an `uriFormat` that opens `http://localhost:%s/index.html` so the browser shows the dashboard rather than a directory listing. |

The Designer owns design decisions and CSS only; the Coder owns markup, data, and runnable-app configuration. Both should stay within their assigned files. The Orchestrator coordinates handoffs and integration.

## Dependencies and coordination

- The page consumes the JSON data, so its rendering logic must match the `projects` schema and handle a failed data load clearly.
- The stylesheet depends on the page's agreed semantic structure and class hooks. Before implementation, Designer and Coder should agree on the card/content structure and selectors; the specified `.dashboard` and `.project-card` hooks are required.
- The launch configuration depends on the app being served from `app/` and `index.html` being present. It has no dependency on the visual styling.
- This is a static app: no package installation, bundler, or application framework is required. The preview uses Python's built-in HTTP server; opening the HTML directly as a `file://` URL is not the expected test because the page loads JSON.

## Phases and parallel work

1. **Agree on the UI contract (sequential).** Designer establishes the information order, accessible semantic structure, responsive card behavior, and CSS hooks. Coder confirms the markup/data interface before writing the page.
2. **Implement independent file scopes (parallel after the contract).** Designer builds `app/styles.css`. Coder builds `app/project-data.json`, `app/index.html`, and `.vscode/launch.json`, using the agreed hooks and brief schema. Data and launch setup can be prepared independently; HTML must use the agreed design contract and data schema.
3. **Integrate and validate (sequential).** Orchestrator checks that the rendered markup and stylesheet agree, confirms data fields appear in cards, and tests the launch configuration from the workspace. Resolve integration issues in the owning file, then repeat validation.

Do not parallelize CSS and markup before agreeing on their shared selectors and structure. Once that interface is fixed, separate file ownership allows styling and implementation to proceed concurrently.

## Validation expectations

- Confirm all four assigned files exist and that `app/index.html` is titled “Project Pulse,” links `styles.css`, and loads `project-data.json`.
- Parse `app/project-data.json` as JSON; verify the top-level `projects` array and required fields on every entry, including useful representative values.
- Preview the page through the configured server. Verify cards render from the data and visibly include project name, owner, status, recent activity, priority, and summary; check the data-load failure state as well.
- Check the layout at narrow and wide viewport sizes, readable spacing and contrast, status/priority clarity, and keyboard-visible focus.
- Parse `.vscode/launch.json` as strict JSON. In VS Code, select **Run Project Pulse Dashboard**, run it, and confirm the browser opens `http://localhost:<port>/index.html` with the dashboard (not a directory listing). Stop the preview server after the smoke test.
- Run `bash scripts/validate-exercise.sh` when the exercise files are integrated; report any unrelated or environment-specific failures separately from dashboard validation.

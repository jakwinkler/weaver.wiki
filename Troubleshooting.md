# Troubleshooting

Start with the exact page, action, and error. Confirm the organization and project before retrying a write. If a change may already have succeeded, read the current record first so the retry does not create duplicates.

| Symptom | First checks |
| --- | --- |
| A project or issue is missing | Correct organization, private-project membership, filters, and pagination |
| Edit or administration controls are absent | Role permissions and project access |
| Board, sprint, calendar, or Gantt view is missing | Tenant plugin installation/enablement and project feature settings |
| A card returns to its previous column | Allowed workflow transition and save error |
| Manual row dragging is unavailable | Clear explicit column sorting; check edit permission |
| WIP limit is exceeded | Limits are warnings; they do not block moves |
| A sprint cannot start | Another sprint may already be active in this project |
| Unfinished issues disappeared from a completed sprint | They return to the backlog on completion |
| A list seems incomplete | Check page size, filters, and the board's current 200-issue fetch limit |
| Email does not arrive | Recipient preference, SMTP configuration, worker/queue, and provider delivery |
| Live updates stop | Connection/session state; refresh before editing stale data |
| A form rejects a request | Required field/mapping, inactive form, rate limit, or CAPTCHA |
| An API client gets 401 | Missing, expired, revoked, or wrong-tenant credentials |
| An API client gets 403 | Scope, role permission, or project membership |
| An API client gets 429 | Back off and reduce request rate |
| A scheduled rule does nothing | Enabled state, UTC schedule, matching issues, worker and Redis health |
| OAuth returns 503 | Provider credentials missing in the running API |
| API proxy returns 502 after container recreation | API health and proxy resolution of the new container address |

## Known limitations observed during documentation

The local source walkthrough found that sprint date labels can show the previous day west of UTC, and some board/backlog assignee labels show an ID fallback. The [sprint guide](https://github.com/jakwinkler/weaver/wiki/Sprints-and-Reports) and [board guide](https://github.com/jakwinkler/weaver/wiki/Boards-and-Views) explain the implications.

The local **Plugins** management page rendered blank after installing the example plugin set. Installation through the local API and issue plugin panels worked, but the management page was not accepted as working. Preserve browser errors and the installed plugin list for diagnosis; do not uninstall data-bearing plugins just to make the page render.

External OAuth/SSO exchanges, SMTP delivery, a real Jira migration, native companion capture/pairing, overnight recurrence, and a production deployment were not verified in this task. Their guides identify the needed checks.

## Report a reproducible problem

Include the installed revision, browser, page, expected result, actual result, and a short sequence using fictional data if possible. For an operator issue, add relevant service health and sanitized error excerpts. Never include cookies, bearer tokens, passwords, private attachment URLs, or a full environment dump.

If the problem only affects one role, say which role and whether the project is private. If it only affects a plugin, include the plugin ID/version and whether the server asset and actual browser screen work.

---

## Technical reference (developers and LLMs)

The guidance above covers everyday use. The details below explain API contracts, implementation, and operational limits.

Use API logs for rejected requests, browser console/network diagnostics for UI failures, and worker/queue diagnostics for background work. Record the exact application/plugin revision before changing anything.

The deployment health endpoint is `/api/v1/health`. It checks a narrow health surface, not every provider or feature. A complete recovery check must repeat the original failed action and verify its saved result.

Do not change `NODE_ENV` to development or enable schema synchronization on a production database as a repair shortcut. Do not clear persistent volumes or uninstall plugins until their data implications and recovery path are understood.

### Source reference

Checked against source revision [`1b1b370`](https://github.com/jakwinkler/weaver/commit/1b1b3704c37b4d1ab09347508d57968e1de38130).

- [apps/api/src/health.controller.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/health.controller.ts)
- [apps/web/src/features/settings/PluginsPage.tsx](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/web/src/features/settings/PluginsPage.tsx)
- [apps/web/src/features/boards/SprintContainer.tsx](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/web/src/features/boards/SprintContainer.tsx)
- [apps/api/src/core/database/database.module.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/core/database/database.module.ts)

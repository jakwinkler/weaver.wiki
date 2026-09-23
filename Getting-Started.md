# Your first project

Create an account, create a project, and add one issue. That is enough to start using Weaver. Add boards, sprints, automation, and other features as your team needs them.

## 1. Sign in or create a workspace

Use the address your administrator provides. To create a new organization, choose **Create account** from the sign-in screen. Enter your display name, email, password, organization name, and organization slug.

The name is what people read. The slug is a short identifier such as `northstar-studio`; use lowercase letters, numbers, and hyphens. Registration creates a new organization and makes you its owner. It is not a way to join an existing team's organization. Ask that team's administrator for access instead.

Google, GitHub, and organization SSO depend on your installation's configuration. See [OAuth Sign In](https://github.com/jakwinkler/weaver/wiki/OAuth-Sign-In) if one of those routes is unavailable.

## 2. Create a project

Open **Projects**, choose **Create Project**, and enter:

| Field | Example | What it means |
| --- | --- | --- |
| Name | Website Launch | The name teammates see |
| Key | WEB | The prefix on issues, such as WEB-1 |
| Description | Plan, build, and launch our website | The project's purpose and scope |

Choose a key with 2 to 10 uppercase letters or numbers, starting with a letter. Treat it as a lasting identifier. Save the project, then open it from the project list or sidebar.

## 3. Create the first issue

Open the project's **Issues** view and use its create action, or press `c` while on a project page. Give the issue a specific outcome, such as “Design the homepage.” Add a description that explains what someone should deliver and how the team will know it is done.

Choose a priority and assignee when useful. A story-point estimate is optional. Save, open the issue, and check that the description and details are correct. See [Working with Issues](https://github.com/jakwinkler/weaver/wiki/Working-with-Issues) for editing, attachments, and bulk updates.

![An example issue with a description, comment, status, estimate, and assignee](https://raw.githubusercontent.com/wiki/jakwinkler/weaver/images/issue.png)

*Example: WEB-3 records the homepage work. Optional plugins add Checklist, Relations, and Timer panels, so your issue screen may have fewer panels.*

## 4. Choose a way to work

Use **Issues** for a sortable list. Use **Board** for status columns. Use **Backlog** and **Sprints** when the team plans in time boxes. The same issue can appear in several views; moving or editing it changes the shared record.

If a view is missing, ask an administrator to check [the installed plugin and project feature settings](https://github.com/jakwinkler/weaver/wiki/Plugins). A missing button can also mean your role cannot perform that action.

## 5. Leave a useful handoff

Add a comment when a decision or result matters to the next person. Use the project **Wiki** for longer material such as launch instructions or a support handbook. Keep an issue focused on one piece of work and link to the longer explanation.

Continue with [Projects and Access](https://github.com/jakwinkler/weaver/wiki/Projects-and-Access) or [Boards and Views](https://github.com/jakwinkler/weaver/wiki/Boards-and-Views).

---

## Technical reference (developers and LLMs)

The guidance above covers everyday use. The details below explain API contracts, implementation, and operational limits.

Registration uses `POST /api/v1/auth/register` with `displayName`, `email`, `password`, `orgName`, and `orgSlug`. Passwords must have 8 to 128 characters. The response establishes the authenticated session and returns the tenant identifier.

Projects are created with `POST /api/v1/projects`. New projects use the default workflow and receive default project-feature records. Tenant plugin installation is a separate layer. See [Developer Reference](https://github.com/jakwinkler/weaver/wiki/Developer-Reference) for authentication, tenancy, and response conventions.

### Source reference

Checked against source revision [`1b1b370`](https://github.com/jakwinkler/weaver/commit/1b1b3704c37b4d1ab09347508d57968e1de38130).

- [apps/web/src/features/auth/RegisterPage.tsx](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/web/src/features/auth/RegisterPage.tsx)
- [apps/api/src/core/auth/auth.service.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/core/auth/auth.service.ts)
- [packages/shared/src/schemas/index.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/packages/shared/src/schemas/index.ts)
- [apps/api/src/modules/projects/project-plugins.service.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/modules/projects/project-plugins.service.ts)

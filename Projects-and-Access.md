# Projects, people, and access

Use a project to group related work and control who can see or change it. Start with a private project, add the people who need it, and enable only the views and plugins the team will use.

## Understand the levels of access

An organization is the workspace you sign into. Projects live inside it. A person's organization role controls broad permissions, while project membership controls access to private project work.

| Role or access | What to expect |
| --- | --- |
| Organization owner/admin | Administrative access across the organization |
| Organization member | Everyday work according to configured permissions and project access |
| Organization viewer | Read-oriented access according to configured permissions and project access |
| Project viewer | Read access to that project; no project writes through the project-access guard |

Default roles are a starting point. Administrators can configure permissions, so ask your administrator when a teammate's controls differ from yours. Joining the organization alone does not give an ordinary member access to every private project.

## Configure a project

Open the project and choose **Settings**. Set the description, lead, workflow, members, issue types, and enabled features as needed. Give the project lead responsibility for triaging incoming work, especially if the project uses intake forms.

Use the members area to add existing organization members and choose the right project role. A private project should only include the people who need its contents. Change one access setting at a time and verify with the affected role before making a larger change.

## Choose visibility deliberately

A public project can expose a public project view and can be read more broadly than a private one. Do not change visibility merely to make an internal screenshot or link easier to share. Review the actual public page before using it as a customer-facing surface.

A public intake form is a separate feature: it accepts requests without granting general project access. See [Intake Forms](https://github.com/jakwinkler/weaver/wiki/Intake-Forms). Private attachments should not be treated as public assets just because their issue or project has a public representation.

## Define how work moves

Administrators manage **Workflows** and **Issue Types**. A workflow contains statuses and transitions; an issue type identifies the kind of work. The default workflow has To Do, In Progress, and Done. A type such as Epic can also affect planning views.

Before changing a shared workflow, consider the projects and existing issues that use it. A status name does not determine completion by itself. Reports rely on workflow status metadata, including whether a status is terminal.

If a user cannot see a project or make a change, check organization membership, project membership, role permissions, and feature enablement in that order. See [Troubleshooting](https://github.com/jakwinkler/weaver/wiki/Troubleshooting).

---

## Technical reference (developers and LLMs)

The guidance above covers everyday use. The details below explain API contracts, implementation, and operational limits.

Project operations use `/projects` and `/projects/:key`; members, issue types, and plugins have project subroutes. Organization membership and project membership are different records. Role permissions use dot-separated keys such as `issues.update` and `pages.read`.

`ProjectAccessService` lets owner/admin roles access project data. For other users, public visibility permits reads; private reads require membership. Writes require membership and reject project-viewer membership. Endpoint permission guards are an additional check, not an alternative to project access.

Tenant data is stored in tenant schemas. Shared identity and memberships live in the public schema. HTTP tenant headers must match the authenticated identity; they are not a way to switch to arbitrary tenant data.

### Source reference

Checked against source revision [`1b1b370`](https://github.com/jakwinkler/weaver/commit/1b1b3704c37b4d1ab09347508d57968e1de38130).

- [apps/api/src/core/tenant/project-access.service.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/core/tenant/project-access.service.ts)
- [apps/api/src/core/tenant/tenant-provisioning.service.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/core/tenant/tenant-provisioning.service.ts)
- [apps/api/src/modules/projects/projects.controller.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/modules/projects/projects.controller.ts)
- [apps/web/src/features/projects/ProjectSettingsPage.tsx](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/web/src/features/projects/ProjectSettingsPage.tsx)

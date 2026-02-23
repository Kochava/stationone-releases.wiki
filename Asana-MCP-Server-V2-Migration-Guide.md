# Asana MCP Server V2 Migration Guide

## ⚠️ Important Notice: V1 Deprecation

**Asana is shutting down their V1 MCP Server on May 11, 2026.**

Asana has released a new version (V2) of their MCP server and will be discontinuing the previous version (V1). This is a change driven by Asana — StationOne has updated its integration accordingly to support the new version.

All users must migrate to the new Asana V2 integration before May 11, 2026 to maintain access to Asana functionality.

---

## Why Is This Happening?

Asana has rebuilt their MCP server from the ground up. The new version (V2) includes:

- **Simpler authorization** — Connecting your Asana account is now easier and more straightforward
- **Fewer, more focused tools** — Streamlined from 43 tools down to 15 core tools for better usability
- **Better performance** — Improved response times and stability

---

## What Does This Mean for You?

### Fewer tools available

Asana has reduced the number of available tools from 43 to 15. The core tools you use most — searching, creating and updating tasks, browsing projects and portfolios — are all still available.

However, some less common features have been removed by Asana in V2 (see [details below](#features-no-longer-available-in-v2)).

### Tool names have changed

Tool names no longer have the `asana_` prefix. For example, `asana_create_task` is now just `create_task`. If you have agents with custom workflows that reference Asana tools by name, you'll need to update them (see migration steps below).

---

## Tools Available in V2

| Tool | What it does |
|------|-------------|
| `search_objects` | Search for tasks, projects, users, goals, teams, tags, and custom fields |
| `get_user` | Get user details by ID, email, or "me" |
| `get_workspace_users` | List all users in a workspace |
| `get_projects` | List projects filtered by workspace or team |
| `get_project` | Get detailed project information |
| `create_project` | Create a new project |
| `get_portfolios` | List portfolios you own |
| `get_portfolio` | Get portfolio details and contents |
| `get_items_for_portfolio` | List projects and goals in a portfolio |
| `search_tasks` | Advanced task search with filters |
| `get_tasks` | List tasks by project, section, tag, or user |
| `get_task` | Get full task details |
| `create_task` | Create a new task |
| `update_task` | Update task properties |
| `get_status_overview` | Get status summary for projects/portfolios (new in V2) |

## Features No Longer Available in V2

Asana has chosen not to include the following features in their V2 MCP server. These are **not available in StationOne or any other MCP client** — this is an Asana limitation, not a StationOne one.

- **Goals management** — Creating, updating, and browsing goals
- **Project sections** — Listing sections within a project
- **Project status updates** — Creating and viewing project status posts
- **Project metrics** — Getting task counts for a project
- **Team queries** — Listing teams, team members, and team projects
- **Task comments** — Reading and posting comments on tasks
- **Task dependencies** — Setting dependencies between tasks
- **Task followers** — Adding or removing followers on tasks
- **Task deletion** — Deleting tasks
- **Attachments** — Viewing attachments on tasks or projects
- **Time periods** — Browsing time periods
- **Workspace discovery** — Listing available workspaces

If you rely on any of these features, you can request them directly from Asana on the [Asana Developer Forum](https://forum.asana.com/).

---

## How to Migrate

### In StationOne Desktop App

1. **Disconnect from V1** (if connected):
   - Go to Integrations → Asana (V1 - Deprecated)
   - Click "Disconnect" or "Remove Connection"

2. **Connect to V2**:
   - Go to Integrations → Asana
   - Click "Connect"
   - Follow the authorization flow

3. **Update Agent Workflows** (if applicable):
   - In Agent Forge, for agents that were using Asana tools, go to Edit agent
   - In the Workflows section, click on the Step(s) using Asana
   - Select the Tools button and ensure the new Asana tools are selected
   - Also remove the `asana_` prefix from any tool names referenced in the Prompt
   - Example: Change `asana_create_task` to `create_task`

4. **Update Operators** (if applicable):
   - Navigate to Workspace Settings
   - Click on Operators
   - Edit each operator that had Asana tools assigned
   - Review and update the tools assigned to the operator to use the new Asana V2 tools

### Testing Your Migration

After migrating, run your agents that use Asana tools and verify they work as expected. If everything runs smoothly, your migration is complete!

---

## Timeline

| Date | Event |
|------|-------|
| **February 11, 2026** | V2 available; migration period begins |
| **May 11, 2026** | ⚠️ V1 shutdown — all V1 connections will stop working |

---

## Additional Resources

- [Asana V2 MCP Server Announcement](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)
- [Asana Developer Forum](https://forum.asana.com/) — For feature requests and questions about V2 tools

---

**Last Updated**: February 23, 2026

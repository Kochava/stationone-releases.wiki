# Asana MCP Server V2 Migration Guide

## ⚠️ Important Notice: V1 Deprecation

**The Asana V1 MCP Server will be shut down on May 11, 2026.**

All users must migrate to the new Asana V2 integration before this date to maintain access to Asana functionality. The V1 server will stop working after May 11, 2026.

---

## Why Migrate to V2?

Asana V2 brings significant improvements:

- **✨ Workspace-Scoped Authorization** - Cleaner permissions model with focused workspace access
- **🚀 Streamable HTTP Transport** - More reliable and performant connection handling
- **🎯 Simplified Tool Set** - Streamlined from 43 tools to 15 core tools for better usability
- **🔧 Easier Setup** - Standard OAuth2 flow without complex registration
- **📊 Better Performance** - Improved response times and stability

---

## What's Changed?

### Connection Type
- **V1**: SSE (Server-Sent Events) transport
- **V2**: Streamable HTTP transport

### Authentication
- **V1**: MCP Auth with dynamic client registration
- **V2**: Standard OAuth2 flow

### Tool Naming
- **V1**: Tools prefixed with `asana_` (e.g., `asana_create_task`)
- **V2**: Clean names without prefix (e.g., `create_task`)

### Tool Count
- **V1**: 43 tools
- **V2**: 15 focused tools

---

## Tool Comparison

### ✅ Available in V2

| V2 Tool | V1 Equivalent | Purpose |
|---------|---------------|---------|
| `search_objects` | `asana_typeahead_search` | Search for tasks, projects, users, goals, teams, tags, and custom fields |
| `get_user` | `asana_get_user` | Get user details by ID, email, or "me" |
| `get_workspace_users` | `asana_get_workspace_users` | List all users in a workspace |
| `get_projects` | `asana_get_projects` | List projects filtered by workspace or team |
| `get_project` | `asana_get_project` | Get detailed project information |
| `create_project` | `asana_create_project` | Create a new project |
| `get_portfolios` | `asana_get_portfolios` | List portfolios you own |
| `get_portfolio` | `asana_get_portfolio` | Get portfolio details and contents |
| `get_items_for_portfolio` | `asana_get_items_for_portfolio` | List projects and goals in a portfolio |
| `search_tasks` | `asana_search_tasks` | Advanced task search with filters |
| `get_tasks` | `asana_get_tasks` | List tasks by project, section, tag, or user |
| `get_task` | `asana_get_task` | Get full task details |
| `create_task` | `asana_create_task` | Create a new task |
| `update_task` | `asana_update_task` | Update task properties |
| `get_status_overview` | *(new in V2)* | Get status summary for projects/portfolios |

### ❌ Not Available in V2

The following V1 tools have been removed in V2. If you rely on these features, please contact support:

- **Goals Management**: `create_goal`, `update_goal`, `update_goal_metric`, `get_goals`, `get_goal`, `get_parent_goals_for_goal`
- **Project Sections**: `get_project_sections`
- **Project Status Updates**: `get_project_status`, `get_project_statuses`, `create_project_status`
- **Project Metrics**: `get_project_task_counts`
- **Team Queries**: `get_projects_for_team`, `get_projects_for_workspace`, `get_teams_for_workspace`, `get_teams_for_user`, `get_team_users`
- **Task Stories/Comments**: `get_stories_for_task`, `create_task_story`
- **Task Dependencies**: `set_task_dependencies`, `set_task_dependents`, `set_parent_for_task`
- **Task Followers**: `add_task_followers`, `remove_task_followers`
- **Task Deletion**: `delete_task`
- **Attachments**: `get_attachment`, `get_attachments_for_object`
- **Time Periods**: `get_time_period`, `get_time_periods`
- **Workspace Discovery**: `list_workspaces`

---

## How to Migrate

### In StationOne Desktop App

1. **Disconnect from V1** (if connected):
   - Go to Integrations → Asana (V1 - Deprecated)
   - Click "Disconnect" or "Remove Connection"

2. **Connect to V2**:
   - Go to Integrations → Asana
   - Click "Connect"
   - Follow the OAuth authorization flow

3. **Update Agent Workflows** (if applicable):
   - In Agent Forge, for agents that were using Asana tools, go to Edit agent
   - In the Workflows section, click on the Step(s) using Asana
   - Select the Tools button and ensure the new Asana tools are selected
   - Also remove the `asana_` prefix from any tool names referenced in the Prompt
   - Example: Change `asana_create_task` to `create_task`

### Testing Your Migration

After connecting to V2, test basic functionality in a chat:

```
Create a task called "Test V2 Migration" in [your project]
```

If the task is created successfully, your migration is complete!

---

## Timeline

| Date | Event |
|------|-------|
| **February 11, 2026** | V2 released; migration period begins |
| **May 11, 2026** | ⚠️ V1 shutdown - all V1 connections will stop working |

---

## Need Help?

- **Questions about missing tools?** Check the [V2 Tool Comparison](#tool-comparison) to find V2 equivalents
- **Feature requests?** Asana controls the V2 tool set - visit [Asana Developer Forum](https://forum.asana.com/) to request features

---

## Additional Resources

- [Asana V2 MCP Server Announcement](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)
- [Asana Developer Console](https://developers.asana.com/)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)

---

**Last Updated**: February 19, 2026
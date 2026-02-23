# MCP Migration Guides

When a third-party provider releases a new version of their MCP server, you may need to update your StationOne connection and workflows. This page outlines the general migration process. Refer to the individual guides below for provider-specific details.

---

## Migration Guides

| Integration | Migration | Deadline |
|-------------|-----------|----------|
| [Asana](Asana-MCP-Server-V2-Migration-Guide) | V1 → V2 | May 11, 2026 |

---

## General Migration Steps

### 1. Disconnect the deprecated integration

- Go to **Integrations** and find the deprecated version (usually marked as "Deprecated")
- Click **Disconnect** or **Remove Connection**

### 2. Connect to the new version

- Go to **Integrations** and find the new version of the integration
- Click **Connect**
- Complete the authorization flow

### 3. Update agent workflows

If you have agents that reference tools from the migrated integration:

- In **Agent Forge**, edit each affected agent
- In the **Workflows** section, click on the step(s) using the integration
- Click **Tools** and select the new version's tools
- Update any tool names referenced in the step prompt (naming conventions may have changed — check the provider-specific guide)

### 4. Update operators

If you have operators with tools from the migrated integration:

- Go to **Workspace Settings → Operators**
- Edit each affected operator
- Update the tool assignments to use the new tools

### 5. Verify

Run your agents that use the migrated integration and confirm they work as expected.

---

*Last updated: February 23, 2026*

# UppFlow for Claude

Connect Claude to [UppFlow](https://uppflow.ai) and use two Dutch skills. **uppflow-inrichten** helps you set up your UppFlow workspace. **uppflow-werkwijze** covers how agents report runs, KPIs, signals, and tasks.

## Install in Claude

1. Open the Claude web app or the Chat tab in Claude Desktop. Go to **Customize → Plugins → Add → Add marketplace → Add from a repository**.
2. Enter **teamalfy-technical/uppflow-claude-plugin** and sync the marketplace.
3. Open **Discover**, select **UppFlow**, and click **Add**.
4. Open the UppFlow plugin, choose **Connect**, and sign in with your UppFlow account.

[Claude plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)

## Install for a Claude Team

An Owner or Primary Owner can upload the UppFlow release ZIP through **Organization settings → Plugins & skills → Add → Upload a plugin**. Under **Inventory**, open the UppFlow row menu and select **Default access → Installed by default**. Verify that UppFlow appears in a member's next session.

[Claude Team plugin guide](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization)

## Maintainers

Keep the plugin version in sync across the marketplace metadata, the marketplace entry, and the plugin manifest. Build the Team ZIP from the plugin directory so the plugin manifest, connector configuration, and skills are at the archive root.

[Source repository](https://github.com/teamalfy-technical/uppflow-claude-plugin) · [MIT license](LICENSE)

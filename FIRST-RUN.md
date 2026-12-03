# First run

Use this Cursor plugin to search the public Meta Ad Library through the hosted Ryze AI MCP server. Start with a competitor you want to research.

1. **Set up in Ryze AI.** Sign in to [Ryze AI](https://www.get-ryze.ai/) or create a workspace. Follow the [installation steps](README.md#install) to add the connector to Cursor.
2. **Add the Ryze AI MCP server directly.** Add the entry from [mcp.json](mcp.json) to your project's `.cursor/mcp.json`, with server URL `https://adlibrary.get-ryze.ai/mcp`. Keep your existing server entries. Accept the connection prompt in Cursor and sign in to Ryze in your browser.
3. **Continue manually.** Search the public Meta Ad Library in your browser and record the results you want to compare. For your own accounts, use Google Ads or Meta Ads directly.

You can search the public Ad Library without connecting an ad account. Connect Google Ads or Meta Ads in Ryze only when you need your own account data. Sign in and authorize the platform to access that data.

Once the connector is ready, start with a read-only request in Cursor:

> Find public Meta Ad Library ads for [competitor]. Show the longest-running ads first. Read only.

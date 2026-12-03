<!-- ryze-readme-header-v7 -->

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-meta-ad-library-cursor-plugin&amp;utm_content=readme_logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/ryze-wordmark-dark.png">
      <img alt="Ryze AI" src="assets/ryze-wordmark-light.png" width="270">
    </picture>
  </a>
</p>

<h1 align="center">Meta Ad Library by Ryze AI - Cursor Plugin</h1>

<p align="center">Research competitors' ads in the public Meta Ad Library. You can also manage your connected Google Ads and Meta Ads accounts from Cursor.</p>

<p align="center"><a href="#workflow-preview">Workflow preview</a> · <a href="#install">Install</a> · <a href="#related-ryze-repositories">Related repositories</a> · <a href="#license">License</a></p>

<p align="center">
  <a href="https://www.get-ryze.ai/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=ryze-meta-ad-library-cursor-plugin&amp;utm_content=readme_badge"><img alt="Ryze AI" src="https://img.shields.io/badge/Ryze_AI-FF6B35"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-16a34a"></a>
</p>

## Workflow preview

<p align="center"><img src="assets/features/skill-and-ryze.gif" width="1280" height="640" alt="Meta Ad Library by Ryze AI - Cursor Plugin workflow comparison"></p>

| Capability | Without [Ryze](https://www.get-ryze.ai/) | With [Ryze](https://www.get-ryze.ai/) |
| --- | :---: | :---: |
| Review public competitor ads | ✅ | ✅ |
| Inspect creative and landing-page details | ✅ | ✅ |
| Search competitor ads from Cursor using the hosted connector | ❌ | ✅ |
| List the longest-running public ads first in Cursor | ❌ | ✅ |
| Query authorized Google Ads and Meta Ads accounts from the same chat | ❌ | ✅ |

You can research competitor ads directly in the Meta Ad Library, or [connect Ryze in Cursor](https://www.get-ryze.ai/developers) to run those searches from chat.

## Install

**In Cursor:**

Open **Cursor › Settings › MCP › Add new MCP server**. Select `http` and enter this URL:

```
https://adlibrary.get-ryze.ai/mcp
```

You can also add this entry to your project's `.cursor/mcp.json`. It matches the included [mcp.json](mcp.json):

```json
{ "mcpServers": { "meta-ad-library-by-ryze-ai": { "url": "https://adlibrary.get-ryze.ai/mcp" } } }
```

Cursor opens a browser tab: sign in to [Ryze](https://www.get-ryze.ai/) and allow access. No API keys. Also works in Claude Code: `claude mcp add meta-ad-library --transport http https://adlibrary.get-ryze.ai/mcp`.

## Requirements

A [Ryze AI](https://www.get-ryze.ai/) account. Connecting accounts works before you start a plan. Ad Library search and the account tools need an active [Ryze](https://www.get-ryze.ai/) plan, which starts with a 7-day trial; the assistant gives you the link the first time a tool needs it.

## What you can do

- **Meta Ad Library**: search Facebook and Instagram ads by competitor domain, Facebook Page id or keyword. Results include the image or video link, ad text, call to action, landing page, start date and days running, with the longest-running ads first. No ad account connection needed.
- **Meta Ads**: account summaries, performance reports, creatives, lead forms, Graph API reads and writes, image uploads.
- **Google Ads**: account summaries and hierarchy, GAQL reports, conversion actions, recommendations, keyword ideas and historical metrics, campaign changes, custom audiences, Customer Match and image assets.

Account tools appear after you connect that platform in [Ryze](https://www.get-ryze.ai/).

## Safety

Read-only tools leave your accounts unchanged. Tools that make changes are marked as writes, and tools that delete data are marked as destructive. All tools respect the permissions of your connected accounts.

## Links

- [Website](https://www.get-ryze.ai?utm_source=github&utm_content=ad-library-cursor-plugin)
- [Privacy policy](https://www.get-ryze.ai/privacy?utm_source=github&utm_content=ad-library-cursor-plugin)
- Support: hello@get-ryze.ai

Meta Ad Library by [Ryze AI](https://www.get-ryze.ai/) is an independent product. It is not affiliated with or endorsed by Meta or Google.

[First run](FIRST-RUN.md)

## Related [Ryze](https://www.get-ryze.ai/) repositories

- [Ryze AI - Meta Ads Claude Skills for Facebook and Instagram Ads](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-meta-ads-skills): Meta Ads Claude skills by [Ryze AI](https://www.get-ryze.ai/) for Facebook and Instagram audits, creative fatigue, overlap, and A/B tests.
- [Ryze AI - Facebook Ads MCP skills for Claude](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-facebook-ads-mcp): Claude skills for Facebook Ads budget pacing, placement reports, Pixel and Conversions API checks, and campaign briefs.
- [Ryze AI - Meta Ad Library MCP and Claude Skills](https://github.com/Ryze-AI-Adgent/ryze-ai-agent-meta-ad-library-mcp): Claude skills to compare captured Meta Ad Library creatives, angles and coverage.

## License

[MIT](LICENSE)

---

<p align="center"><a href="https://www.get-ryze.ai/">Ryze AI</a> · <a href="https://help.get-ryze.ai/">Help Center</a></p>

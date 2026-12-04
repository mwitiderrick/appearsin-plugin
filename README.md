# AppearsIn plugin for Claude

This plugin bundles the AppearsIn connector (`https://mcp.appearsin.com/mcp`) with one skill, **appearsin**: read and
act on your AppearsIn workspace from Claude.

- **Visibility score**: the share of your tracked questions whose latest ChatGPT, Perplexity, Gemini and Google AI
  Overview answers name your brand, and the competitors named instead.
- **Questions**: tracked questions with their estimated monthly AI searches, the country each is asked from
  (35 countries), Search Console question ideas, and which questions get daily checks.
- **Accuracy**: what AI answers get wrong about you, checked against your brand facts, with the pages they cite.
- **AI readiness**: an audit of your site (robots.txt access for each AI crawler, llms.txt, sitemap, page checks)
  with a fix for each problem.
- **AI crawler visits**: which AI crawlers came to your site in the last 30 days and what they read.
- **Lists to get on**: the "best X" and "alternatives" articles AI answers cite, whether you are on them, and a
  pitch draft for each.
- **Reddit**: threads where your product fits, with reply drafts to review, copy or skip. Nothing is posted from
  Claude: copy a draft and post it yourself, or approve it in the AppearsIn app.

Install it from the Claude directory, connect AppearsIn on the plugin's Connectors tab and sign in with your
AppearsIn account.

**What has an effect outside AppearsIn.** Starting a readiness audit makes about 15 plain HTTP requests to your own
site. Nothing else does: every other tool only reads or changes your AppearsIn workspace, and no tool posts anywhere. No tool charges money; paid add-ons are bought
in the app.

**Data the plugin sends.** The skill runs in Claude and sends nothing itself. The connector sends AppearsIn what you
ask it to read or change in your workspace. Sign-in uses OAuth on appearsin.com; the plugin holds no API keys. See the
[privacy policy](https://appearsin.com/privacy) and [terms](https://appearsin.com/terms).

Docs: [appearsin.com/docs/mcp](https://appearsin.com/docs/mcp/). Support: hello@appearsin.com.

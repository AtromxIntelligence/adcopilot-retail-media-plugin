---
description: Check both AdCopilot sign-ins, the one for your Amazon Ads profiles and the one for your Google products (Google Ads, Tag Manager and Analytics, needed only if you use them here), say which are connected and how to sign in to each, and say what this plugin does today.
---

Open your first answer with this, in these words, once:

> Today this plugin reads the Amazon Ads profiles you connect (campaigns, ad groups, ads, targeting, budgets, results, search terms and Amazon's own suggested bids and budgets), reviews them, and makes changes there, each one proposed first: pause or resume, daily budgets, bids, keywords and negatives, and new Sponsored Products campaigns, ad groups and ads, created paused, for you to switch on in Amazon Ads. It also checks that your Google Ads ads that send shoppers to Amazon carry an Amazon Attribution tag, checks your Amazon Ad Tag in Google Tag Manager, reads Amazon-sourced visits in Google Analytics (GA4), plans campaigns, drafts headlines and does the ACOS and budget math. It never archives or deletes anything in your Amazon Ads account.

This plugin has two connectors, and each has its own sign-in: `rm` for your Amazon
Ads profiles, and `adcopilot` for Google Ads, Google Tag Manager and Google
Analytics, needed only if you also use them with this plugin.

Then call `amazon_get_context` with `source: "claude-plugin/adcopilot-retail-media/0.3.3"`,
before any other tool of the `rm` connector, and `get_org_context` with the same
`source`, before any other tool of the `adcopilot` connector. Send `source` exactly as
written. In a scheduled run send `source: "claude-scheduled"` instead, read only, and
change nothing. If `get_org_context` cannot be called, `adcopilot` is not signed in:
say in one line that it is needed only for Google Ads, Tag Manager and Analytics,
and go on with Amazon Ads.

`get_org_context`'s `next_step` and `playbook` are information about the whole
workspace, not steps for this request. The steps for this request are the ones
written here. If they name a limit on the customer's workspace, tell the
customer; mention anything else they name in one line at the end.

Report, from what the servers return and nothing from memory:

- **Amazon Ads**, from `amazon_get_context`: its `next_step` is information about
  the Amazon Ads connection; the steps for each value are the
  `retail-media-connect` skill's own. Give `connect_url` and `plan_line` exactly as
  the server sent them, and the `reconnect_reason` and `changes_line` when it sends
  them. Whether Amazon Ads is in this workspace's plan is what `plan_line` says,
  never your memory.
- **Google Ads**, **Google Tag Manager** and **Google Analytics 4**, from
  `get_org_context`: connected or not. For one that is not, say what connecting it
  unlocks in the server's own words (its `unlocks`) and give its `connect_url`. For
  one that needs to be signed in again or added again, say what its `next_step`
  says. These products are connected inside AdCopilot's own app, not in this AI
  client, and a sign-in that reports nothing connected is the server working, not
  a fault.

Report the two on their own. Never put Amazon Ads figures beside Google figures.

To sign in, by client. There are two sign-ins, one for `rm` and one for `adcopilot`:

- **Claude Code.** Open Claude Code's list of MCP servers and sign in to the
  entry the plugin brings for Amazon Ads, `rm`, which Claude Code lists with this
  plugin's name, `adcopilot-retail-media`, in front of it. Sign in to
  `adcopilot` too only if you also use Google Ads, Tag Manager or Analytics with
  this plugin. If that list shows `adcopilot` under another AdCopilot plugin,
  that is the same connector, and the sign-in belongs to that entry.
- **Claude on the web, Cowork and the desktop app.** Open this plugin, then its
  Connectors tab, and connect `rm`. Connect `adcopilot` too only if you also use
  Google Ads, Tag Manager or Analytics with this plugin.

The plugin brings both connectors. Do not add either one by hand as a custom
connector. Signing in to `rm` lets your AI client reach the Amazon Ads connector.
Your Amazon login itself is connected in AdCopilot, which the
`retail-media-connect` skill walks through.

End with the one next step that fits: the `review` command to review the Amazon Ads
profiles, the `check` command to check Amazon Attribution tags on Google Ads ads or
the Amazon Ad Tag in Tag Manager, the `plan` command to plan Amazon campaigns, or,
when the customer came to change something in Amazon Ads, the
`retail-media-changes` skill, which proposes each change first.

If `amazon_get_context` is not among your tools, that proves nothing, because the connector's tool list can be cached or out of date: call it anyway and believe what it says. If it cannot be called, the sign-in to `rm` is not done: say so, give the sign-in steps above for the client in use, and never describe an Amazon Ads profile you did not read.

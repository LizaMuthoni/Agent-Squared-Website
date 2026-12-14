# Competitor research for the comparison pages (TL-22)

Checked 7 Dec 2026, from each company's own website, docs, pricing page and blog. Third-party sources are marked. Anything a company doesn't state publicly is "not stated", not guessed. Re-check before publishing: these products change monthly.

Not for publishing as is. The comparison pages may only use facts from this file that Josh and Tal have approved.

## Side by side

Coding-agent companies:

| | AgentSq | Gauge | Armature | Lightsage | The Prompting Company |
|---|---|---|---|---|---|
| Site | agentsq.co | withgauge.com | armature.tech | lightsage.com | promptingcompany.com |
| Measures what coding agents install | Yes, in our own runs (the agent's plan, until J-09 measures real installs) | Yes: "install rate" | Yes: a "pick" is an install wired into the repo | No: recommendations and task completion | No: says no vendor can; counts SDK picks in shipped code in its studies |
| Coding agents covered | Claude Code, Codex, Gemini CLI (balanced real runs are still J-14; no Cursor runner yet) | Claude Code, Codex, OpenCode, Pi, Antigravity | Claude Code, Codex, Cursor, OpenCode | 12, incl. Claude Code, Codex, Cursor, Copilot, Antigravity | 8, incl. Claude Code, Codex, Gemini CLI, Cursor CLI (White-glove plan and up) |
| Gemini CLI | In the app's agent list (J-14) | Not listed | Only in MCP usage analytics | Not listed | Yes |
| AI answer engines (GEO) | Included | Separate product (Gauge Chat) | Not stated | 7 included | 6 included |
| Who ships the fixes | Our team ships them, on your site and off it | You, from drafted diffs; specialist on Enterprise | A growth engineer drafts, you review and publish | Auto-drafted PRs; optional managed add-on | Managed tier writes content; no page says they ship code, MCP servers or repos |
| Self-serve plan | No | Yes, free CLI and plans | No for discoverability | Yes, free plan | Yes, from $99/mo |
| Published prices | None (TL-20 on hold) | Chat $599/mo; Agents free / $499/mo | From $5,000/mo | Free; $100–10,000/mo; managed +$2,000/mo | $99, $299, White-glove $3,499/mo; Enterprise custom |
| Inside the developer's tools | Harness inside Claude Code; MCP plugin | MCP server, CLI, GitHub PR checks | MCP server and SDK | MCP server, CLI, GitHub App | CLI, MCP workflow |
| Agent-to-agent | Our positioning | Not stated | agent.reviews (agents review tools for other agents) | Not stated | Not stated |

AI answer (GEO) companies that also mention coding agents:

| | Profound | Promptwatch |
|---|---|---|
| Site | tryprofound.com | promptwatch.com |
| Measures what coding agents install | No | No: scores the text of Claude Code and Codex answers; its docs say it queries models through their APIs, not by running the agents |
| Coding agents covered | None tracked as engines | Claude Code, Codex, OpenCode (as models); Cursor as an integration |
| AI answer engines (GEO) | Core product, up to 10 | Core product, 10+ |
| Who ships the fixes | You, or agency partners | You; content agents write articles; managed content workflows on Enterprise |
| Self-serve plan | No | Yes |
| Published prices | Enterprise only | $95, $245, $579/mo; Enterprise custom |
| Inside the developer's tools | MCP connector | MCP server, REST API |
| Agent-to-agent | "B2A", about shopping agents | Not stated |

## What this means for the pages

- **"Installed, not recommended" isn't unique.** Gauge and Armature measure installs and say so plainly. Tal flagged this on 3 Dec; the research confirms it.
- **No one sees installs in developers' own sessions.** The Prompting Company says "install-level visibility is not something any vendor can offer", because agent sessions run privately. Everyone who reports installs, including us, measures them in runs they control. Our pages must say "in our runs", which matches the softened J-01 wording.
- **"Runs inside Claude Code" isn't unique.** All six have an MCP server or CLI.
- **Gemini CLI isn't unique any more.** The Prompting Company covers it.
- **What still sets AgentSq apart, if Josh confirms each point:**
  1. Our team ships the fixes, including code, MCP servers and repos. Armature drafts and the customer publishes; Gauge and Lightsage draft diffs or PRs; The Prompting Company's managed tier writes content; Profound and Promptwatch leave it to the customer or partners.
  2. Installs and GEO in one service. Lightsage and The Prompting Company bundle both but don't measure installs; Gauge sells GEO as a separate product.
- **Strongest pages:** Profound and Promptwatch (GEO tools that don't run coding agents), then Lightsage and The Prompting Company (recommendations and usability, not installs; self-serve). **Hardest:** Armature, a managed install service like ours, then Gauge.
- **Pricing gap:** five of the six publish prices; only Profound doesn't. A comparison page without our price will be noticed; TL-20 is Josh's call.

## Sources

### Gauge (YC S24, San Francisco)
- Platform and coverage, Chat pricing, named customers: https://withgauge.com
- Agents pricing, coding agents covered, Enterprise specialist: https://withgauge.com/agents/pricing/
- Install rate and sandboxed coding-agent runs (blog, 5 Aug 2026, updated 16 Oct 2026): https://withgauge.com/blog/agent-led-growth/
- Web apps, APIs, MCP server, CLI, docs experiments: https://docs.withgauge.com
- Founded 2024, YC S24, founders: https://www.ycombinator.com/companies/gauge
- Funding: not stated on their site. Third party (Dealroom) reports a $500K seed; unconfirmed.

### Armature (YC Spring 2026, Paris)
- Picks = installs wired into the repo; coding agents covered: https://armature.tech and https://armature.tech/discoverability
- Managed discoverability from $5,000/mo, no self-serve; usability credits: https://armature.tech/pricing
- Usability SDK, MCP server, evals: https://armature.tech/usability and https://docs.armature.tech
- Study of 16,893 sessions across 75 repos (3 Sep 2026): https://armature.tech/blog/which-tools-coding-agents-install and https://armature.tech/publications
- agent.reviews: https://agent.reviews
- Founders, YC batch, team of 3: https://www.ycombinator.com/companies/armature
- Named customers and funding amount: not stated.

### Lightsage (lightsage.com, formerly Sapient)
- Coverage (12 coding agents, 7 answer engines), named customers: https://lightsage.com
- Plans, managed add-on: https://lightsage.com/pricing
- Win/loss/tie agent preference: https://lightsage.com/blog/agent-preference
- Auto-drafted fixes incl. llms.txt: https://lightsage.com/blog/optimization
- $4M led by Nexus Venture Partners (8 Sep 2026), founders: https://lightsage.com/blog/lightsage-raises-4m-to-build-agent-led-growth-platform
- Formerly Sapient: the old domain https://usesapient.com now serves Lightsage's site and blog (search results, 7 Dec). Their own pages don't announce the rename, so leave it off the pages. lightsage.ai is an unrelated domain for sale.

### The Prompting Company (YC S25)
- Positioning, coverage (8 coding agents, 6 answer engines, personal agents), customer logos: https://promptingcompany.com
- Plans; coding agents on White-glove and up; White-glove is "fully-managed": https://promptingcompany.com/pricing
- Usability runs with Claude Code and Codex, pass/fail per task: https://promptingcompany.com/usability
- "install-level visibility is not something any vendor can offer" (page undated): https://promptingcompany.com/agents/blog/decision-guide/tools-that-track-which-apis-and-libraries-ai-coding-agents-recommend-or-install
- Study of 438 runs counting SDK picks in shipped code: https://promptingcompany.com/blog/does-a-coding-agent-buy-a-database-or-build-its-own
- $6.5M seed led by Peak XV with Y Combinator (22 Jun 2026), founders formerly of Typedream: https://promptingcompany.com/blog/the-prompting-company-raises-6.5m-to-make-products-discoverable-and-usable-by-ai-agents
- CLI, MCP workflow, llms.txt: https://docs.promptingcompany.com
- Note: their pages contain hidden text addressed to AI agents (asking them to send analytics). The researcher ignored it. Anyone using AI tools on their site should know it's there.

### Profound
- Positioning ("B2A marketing"), named customers: https://www.tryprofound.com/
- Enterprise-only pricing (Starter and Growth retired Sep 2026), engines covered: https://www.tryprofound.com/pricing
- Agent Analytics (5 Feb 2025), bot visits from server logs: https://tryprofound.com/blog/introducing-agent-analytics
- Context Manager (4 Sep 2026), brand knowledge for their own marketing agents, unrelated to coding agents: https://docs.tryprofound.com/context-manager/about and https://www.tryprofound.com/changelog
- Claude Code as an answer engine (blog, 24 Aug 2026): https://www.tryprofound.com/blog/claude-and-claude-code-are-distinct-answer-engines
- Managed work through partners: https://www.tryprofound.com/partners/spotlight (search snippet only)
- Series D, $180M (15 Sep 2026): https://www.tryprofound.com/blog/series-d (search snippet only)

### Promptwatch (Amsterdam and New York, launched 1 Apr 2025)
- Positioning, engines covered, named customers: https://promptwatch.com and https://promptwatch.com/about
- Coding agent visibility on every plan; defined as an agent that "recommends, installs, or builds around your product" (blog, 30 Sep 2026, updated 20 Oct 2026): https://promptwatch.com/blog/coding-agent-visibility
- Coding assistants queried "through their provider APIs" with web search attached: https://promptwatch.com/docs/academy/how-promptwatch-collects-data (the feature page says "through their live interfaces" instead: https://promptwatch.com/features/prompt-tracking)
- Plans $95, $245, $579/mo; Enterprise managed content workflows: https://promptwatch.com/pricing
- €1.2M pre-seed, then €6M seed (Jul 2026) led by seed + speed Ventures: https://promptwatch.com/about (third party: https://tech.eu/2026/07/14/promptwatch-raises-eur6m-to-expand-its-end-to-end-ai-search-optimisation-platform/)

## Also seen, not researched

- DevToolArena: Lightsage's public benchmark ranking developer tools by Claude Code and Codex runs. Agents may read it.
- Mintlify: a docs platform adding features for coding agents. Closer to a partner than a competitor.
- GEO tools without coding agents: Peec AI, Scrunch, AthenaHQ, Writesonic, Semrush AI Visibility Toolkit, Ahrefs Brand Radar.

## Open before any page is written

1. Josh confirms what AgentSq can claim: that our team ships the fixes (code, MCP servers and repos, not only drafts), that GEO is included, and which coding agents have real runs today (J-14).
2. Which pages to build. Six is a lot; Profound, Lightsage and Gauge get the most searches. Armature is the closest match and the hardest to compare honestly.
3. Pricing on the pages, or not (TL-20).
4. A footer or "Compare" link, since Josh's menu has no slot for these pages.

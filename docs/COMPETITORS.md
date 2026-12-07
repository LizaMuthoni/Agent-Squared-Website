# Competitor research for the comparison pages (TL-22)

Checked 7 Dec 2026, from each company's own website, docs, pricing page and blog. Third-party sources are marked. Anything a company doesn't state publicly is "not stated", not guessed. Re-check before publishing: these products change monthly.

Not for publishing as is. The comparison pages may only use facts from this file that Josh and Tal have approved.

## Side by side

| | AgentSq | Gauge | Armature | Lightsage | Profound |
|---|---|---|---|---|---|
| Site | agentsq.co | withgauge.com | armature.tech | lightsage.com | tryprofound.com |
| Measures what coding agents install | Yes (the agent's plan, until J-09 measures real installs) | Yes: "install rate" | Yes: a "pick" is an install wired into the repo | No: recommendations and task completion | No |
| Coding agents covered | Claude Code, Codex, Gemini CLI, Cursor (in the app; balanced real runs are still J-14) | Claude Code, Codex, OpenCode, Pi, Antigravity | Claude Code, Codex, Cursor, OpenCode | 12, incl. Claude Code, Codex, Cursor, Copilot, Antigravity | None tracked as engines |
| Gemini CLI | In the app's agent list (J-14) | Not listed | Only in MCP usage analytics | Not listed | Not listed |
| AI answer engines (GEO) | Included | Separate product (Gauge Chat) | Not stated | 7 included | Core product, up to 10 |
| Who ships the fixes | Our team ships them, on your site and off it | You, from drafted diffs; specialist on Enterprise | A growth engineer drafts, you review and publish | Auto-drafted PRs; optional managed add-on | You, or agency partners |
| Self-serve plan | No | Yes, free CLI and plans | No for discoverability | Yes, free plan | No |
| Published prices | None (TL-20 on hold) | Chat $599/mo; Agents free / $499/mo | From $5,000/mo | Free; $100–10,000/mo; managed +$2,000/mo | Enterprise only |
| Inside the developer's tools | Harness inside Claude Code; MCP plugin | MCP server, CLI, GitHub PR checks | MCP server and SDK | MCP server, CLI, GitHub App | MCP connector |
| Agent-to-agent | Our positioning | Not stated | agent.reviews (agents review tools for other agents) | Not stated | "B2A", about shopping agents |

## What this means for the pages

- **"Installed, not recommended" isn't unique.** Gauge and Armature measure installs and say so plainly. Tal flagged this on 3 Dec; the research confirms it.
- **"Runs inside Claude Code" isn't unique either.** All four have an MCP server, and Gauge and Lightsage have CLIs.
- **What still sets AgentSq apart, if Josh confirms each point:**
  1. Our team ships the fixes. Armature's growth engineer drafts and the customer publishes; Gauge and Lightsage draft diffs or PRs; Profound leaves it to agency partners.
  2. Installs and GEO in one service. Only Lightsage also bundles both, and it doesn't measure installs.
  3. Gemini CLI coverage. None of the four lists it for discoverability, but it only holds once J-14 has real Gemini CLI runs.
- **Strongest pages:** Profound (GEO tool, no coding agents or installs) and Lightsage (recommendations, not installs; self-serve). **Hardest:** Armature, which is a managed install service like ours. Gauge sits between.
- **Pricing gap:** all four publish something except Profound. A comparison page without our price will be noticed; TL-20 is Josh's call.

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

### Lightsage (lightsage.com; lightsage.ai is an unrelated domain for sale)
- Coverage (12 coding agents, 7 answer engines), named customers: https://lightsage.com
- Plans, managed add-on: https://lightsage.com/pricing
- Win/loss/tie agent preference: https://lightsage.com/blog/agent-preference
- Auto-drafted fixes incl. llms.txt: https://lightsage.com/blog/optimization
- $4M led by Nexus Venture Partners (8 Sep 2026), founders: https://lightsage.com/blog/lightsage-raises-4m-to-build-agent-led-growth-platform
- **"Formerly Sapient" is not confirmed** on their own site; only a third-party profile says it. Don't use it on a page.

### Profound
- Positioning ("B2A marketing"), named customers: https://www.tryprofound.com/
- Enterprise-only pricing (Starter and Growth retired Sep 2026), engines covered: https://www.tryprofound.com/pricing
- Agent Analytics (5 Feb 2025), bot visits from server logs: https://tryprofound.com/blog/introducing-agent-analytics
- Context Manager (4 Sep 2026), brand knowledge for their own marketing agents, unrelated to coding agents: https://docs.tryprofound.com/context-manager/about and https://www.tryprofound.com/changelog
- Claude Code as an answer engine (blog, 24 Aug 2026): https://www.tryprofound.com/blog/claude-and-claude-code-are-distinct-answer-engines
- Managed work through partners: https://www.tryprofound.com/partners/spotlight (search snippet only)
- Series D, $180M (15 Sep 2026): https://www.tryprofound.com/blog/series-d (search snippet only)

## Open before any page is written

1. Josh confirms what AgentSq can claim: that our team publishes the fixes (not only drafts them), that GEO is included, and which coding agents have real runs today (J-14).
2. Whether to keep all four pages. Armature is the closest match and the hardest to compare honestly.
3. Pricing on the pages, or not (TL-20).
4. A footer or "Compare" link, since Josh's menu has no slot for these pages.

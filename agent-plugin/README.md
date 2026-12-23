# ATSPrep plugin

Resume and job-search tools for your agent, from [ATSPrep](https://atsprep.com). It connects one hosted MCP server and adds five skills that say which tool to call and when to ask you first. There is no account, no API key and no code to run.

| Skill | What it does |
| --- | --- |
| `resume-ats-check` | Scores a resume and walks through the fixes, worst first. |
| `tailor-resume-to-job` | Matches a resume to a job post, shows the missing keywords and rewrites your own lines. |
| `interview-prep` | A mock interview, one question at a time, with feedback on each answer. |
| `cover-letter` | Drafts a cover letter or resignation letter from your real experience. |
| `linkedin-profile-polish` | Checks your LinkedIn headline and About section and writes headline options. |

Try: "Here's a job link and my resume. What am I missing, and which lines should I change?"

## What it sends

Every tool call goes to `https://atsprep.com/mcp`, which is run by ATSPrep. The tools are read-only and no resume text is stored. Resume bullets are scored, and some wording is drafted, by open models on Cloudflare Workers AI. ATSPrep logs the tool name, whether it worked and how long it took, never your text. The server decides which tools exist, so they can change without a new version of this plugin.

Tool by tool: [references/privacy.md](skills/resume-ats-check/references/privacy.md). Full policy: [atsprep.com/privacy](https://atsprep.com/privacy#mcp).

## Support

support@atsprep.com, or [open an issue](https://github.com/Devabubakar/atsprep-skills/issues). Setup for other clients: [atsprep.com/mcp](https://atsprep.com/mcp).

MIT licensed. The ATSPrep name and logo are not covered by the license.

---
name: cover-letter
description: Draft a cover letter, or a resignation letter, with ATSPrep's free letter builders using only the user's real experience, then fill its gaps together. Use when someone asks for a cover letter for a job, a letter to go with an application, or a polite resignation letter.
license: MIT
compatibility: Needs network access to https://atsprep.com.
metadata:
  author: ATSPrep
  homepage: https://atsprep.com/mcp
  version: "1.2.0"
---

# Cover letter

ATSPrep's letter builders are rule-based: they assemble a clear letter from what the user gives and leave visible gaps rather than inventing. Web versions: https://atsprep.com/tools/cover-letter-builder and https://atsprep.com/tools/resignation-letter-builder.

## How to call ATSPrep

Call the tools of the `atsprep` MCP server this plugin connects (`https://atsprep.com/mcp`, no sign-in) by name. Some clients add a prefix, e.g. `mcp__atsprep__check_resume`.

Arguments and limits for every tool are in [references/tools.md](references/tools.md). What leaves the machine is in [references/privacy.md](references/privacy.md). Tell the user before sending their text to ATSPrep the first time.

## Cover letter steps

1. Gather the job post (`fetch_job_post` for a link), the user's resume text and name, and, if they have them, one or two real results with numbers and why they want this company, in their own words.
2. Check `draft_cover_letter`'s arguments in references/tools.md, then call it. Pick `style`: classic (default), direct, or career-change.
3. Show the letter. Point out any placeholder or thin spot and ask the user for the missing detail rather than filling it in yourself.
4. Polish the wording on request, keeping every fact the user's own. Keep it under one page.

## Resignation letter steps

1. Ask for their name, manager, company, role, notice (1w, 2w, 4w or a number of days) and tone (formal, warm or short).
2. Call `draft_resignation_letter`. It works out the last working day from the date and notice.
3. Show the letter and remind the user to check the notice period in their contract.

## Honesty rules

- Never add a number, employer, tool, credential or result the user didn't give you. If a line would be stronger with a number, ask for it.
- Only add a missing keyword if the user confirms they really have that skill.
- AI tool results come back already filtered for made-up facts. Hold your own edits to the same standard.

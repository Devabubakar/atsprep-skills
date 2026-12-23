# ATSPrep MCP tools

Endpoint: `https://atsprep.com/mcp` (MCP streamable HTTP, no auth). Call any tool with:

```sh
node scripts/atsprep.mjs <tool> key=value key=@file.txt
```

Or, if the ATSPrep MCP server is connected to your agent, call the tool directly by name.
Tools marked **AI** draft wording with a model on Cloudflare Workers AI. Resume and bullet scores use one too. See privacy.md for what each tool sends.

## check_resume

Use this when the user shares a resume (pasted text or a file's text) and wants it checked, scored, reviewed for ATS problems, or wants to know what to fix. The headline score is resumeQuality (0 to 100); score is its compatibility alias. Adding job_description never replaces it with job fit. jobFit and keywordCoverage are returned separately; never average these metrics. The AI writer scores the resume and each line, with rules fallback when unavailable. Returns weakest_bullets (top 3 weakest lines), issues, locations and import counts. Follow up by calling open_in_studio with resume_text so the user can apply fixes and export a PDF. Pass language when the resume isn't in English. Resume up to 30,000 characters. Rules version 2026-12-10.1.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `target_role` | string | no | Optional. The job title the candidate is applying for. max 120 chars |
| `job_description` | string | no | The full job posting as plain text, including its requirements (120–20,000 characters). For a link, call fetch_job_post first. max 20000 chars |
| `language` | string | no | The resume's language as an ISO 639-1 code ("fr", "tr", "es"). Pass it when the resume isn't in English: rules that judge English wording are skipped for it. max 12 chars |

## match_job

Use this when the user has a resume and a job posting and asks how well they match, what keywords are missing, or whether to apply. For rewrites, use tailor_resume instead. Returns the Studio's resumeQuality as the headline, jobFit separately, and keywordCoverage (also coverage for compatibility). Never average them. Lists top_gaps (the 3 highest-priority missing requirements), weakest_bullets, matched and missing terms, their posting sentences, match types, weights and required/preferred coverage. Follow up by calling open_in_studio with resume_text so the user can apply each line's fix (or tailor_resume for job-specific bullet rewrites). Quality uses the versioned judge with rules fallback; keyword coverage uses fixed rules. Posting 120–20,000 characters. Rules version 2026-12-10.1.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `job_description` | string | yes | The full job posting as plain text, including its requirements (120–20,000 characters). For a link, call fetch_job_post first. max 20000 chars |

## check_bullets

Use this when the user wants a few resume bullet points checked without sending the whole resume. Give each resume bullet a score, a verdict and specific fixes with stable codes: weak openers, missing scale or result, numbers that show neither, hard-to-believe claims, first person, vague claims. Scored as check_resume scores bullets, with the same severities. Up to 30 bullets of up to 600 characters each; blank items are skipped and reported by index. Rules version 2026-12-10.1.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `bullets` | array | yes | One resume bullet per item, at most 30. |
| `language` | string | no | The bullets' language as an ISO 639-1 code ("fr", "tr"). Pass it when they aren't in English: rules that judge English wording are skipped. max 12 chars |

## open_in_studio

Use this when handing off after check_resume or match_job, or whenever the user wants to edit their resume, apply the fixes, pick a template or download it. The PDF downloads there at a score of 90, or once every line is fixed. Returns a pre-loaded ATSPrep Studio link with the resume encoded in the URL #fragment, which is never sent to a server.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |

## list_templates

Use this when the user asks for resume templates, designs or example resumes for a role. List ATSPrep's resume designs, each with a link that opens Studio in that design, and the example resumes by role, each with a link that opens it in Studio and a preview image.

No arguments.

## suggest_roles

Use this when the user asks what jobs or roles they could apply for, or what their resume fits. Read the resume against what postings for each of 60 roles (office, health, retail, hospitality, trades, tech, sales, design and more) usually ask for, phrased as postings in Kenya, the Gulf, India, the UK and the US put it, and return up to 3 roles: how many of those asks the resume shows (a count, never a percent), its strongest ones, the first gaps, whether it matches their own job title, and search links for openings near them. These are typical asks, not a real posting: then ask the user for a real opening and run match_job or tailor_resume on it. Never tailor a resume to the typical asks.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `location` | string | no | Optional. The city or country to search openings in; defaults to the resume's own location. max 120 chars |

## fetch_job_post

Use this when the user gives a job posting link instead of its text; then pass the result to the job tools. Read a public job posting from its link and return the title, company, location and full description as plain text, ready for match_job, tailor_resume, keyword_scan or interview_questions. Reads LinkedIn, Greenhouse, Lever, Ashby, SmartRecruiters, Workable, Workday and most company careers pages. Some sites block reading; then read the page with your own browsing, or ask the user to paste the text. With questions: true it also returns the application form's questions where the site publishes them; eeo, legal, consent, ai-use and trap questions are the user's to answer.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `url` | string | yes | The job posting's public link (https). max 2000 chars |
| `questions` | boolean | no | Also return the posting's application form questions (Greenhouse, Lever, Ashby, Workable), each with a kind: profile, experience, free-text, eeo, legal, consent, ai-use or trap. |

## keyword_scan

Use this when the user has only a job posting (no resume yet) and wants its key skills and keywords. List the skills, tools and requirements a job posting asks for, ranked by how hard it leans on each (repetition, position, required or preferred headings), with the high-priority ones flagged. Use match_job to see which a resume already shows. Posting 120–20,000 characters. Rules version 2026-12-10.1.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `job_description` | string | yes | The full job posting as plain text, including its requirements (120–20,000 characters). For a link, call fetch_job_post first. max 20000 chars |

## tailor_resume (AI)

Use this when the user wants their resume rewritten or tailored for a specific job posting. Returns the original resume's resumeQuality as the headline, with jobFit and keywordCoverage separately; never average them or claim suggested edits are already applied. Lists missing posting terms and suggested rewrites that preserve facts and ownership; a probable qualitative outcome is a suggestion to keep only if true. Never invent exact figures, names or tools. Each edit lists borrowed posting terms; confirm_with_user lists terms to confirm before adding. End with next_step, the link to check edits and download in ATSPrep. Part of the answer is drafted by an AI model (Gemma 4, with Llama 3.3 70B as a backup, on Cloudflare Workers AI) behind ATSPrep's guard, which drops any figure, name or tool the user's text doesn't contain. If the AI part is unavailable, the rule-based part still comes back and ai.message says why.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `job_description` | string | yes | The full job posting as plain text, including its requirements (120–20,000 characters). For a link, call fetch_job_post first. max 20000 chars |

## improve_bullet (AI)

Use this when the user wants one resume bullet rewritten. Check it as check_bullets does (score, verdict, fixes). Leave a strong line alone. Otherwise return one finished suggestion. A suggestion may include a probable result of the work: keep it only if true. Never invent figures, names or tools. The AI drafts run on Cloudflare Workers AI. If unavailable, the check still comes back and ai.message says why.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `bullet` | string | yes | One resume bullet. max 600 chars |
| `role` | string | no | Optional. The job title this bullet sits under. max 200 chars |
| `company` | string | no | Optional. The employer this bullet sits under. max 200 chars |
| `current` | boolean | no | True if this is a current role. |
| `resume_text` | string | no | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |

## write_summary (AI)

Use this when the user wants a resume summary or professional profile written from their resume. Draft professional summaries from a resume: rule-based drafts built from its title, skills and the bullets that carry a figure, plus AI drafts that use only facts in the resume. Part of the answer is drafted by an AI model (Gemma 4, with Llama 3.3 70B as a backup, on Cloudflare Workers AI) behind ATSPrep's guard, which drops any figure, name or tool the user's text doesn't contain. If the AI part is unavailable, the rule-based part still comes back and ai.message says why.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | yes | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `target_title` | string | no | Optional. The job title the summary should aim at. max 200 chars |

## action_verbs

Use this when the user wants stronger verbs or synonyms for resume wording. Suggest resume action verbs. Pass a weak opener ("responsible for", "helped") for direct swaps and why they read weak, or the work in plain words ("trained new staff", "cut costs") for the matching verb groups with an example bullet. Leave query empty for every group.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `query` | string | no | Optional. A weak verb or phrase, or the kind of work in plain words. max 200 chars |

## generate_linkedin_headline

Use this when the user wants new LinkedIn headline ideas. Write LinkedIn headline options from the user's answers, each in a proven pattern (title and focus, title and result, title and who you help…), with its length and roughly what shows in search before the cut. Uses only the answers given.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `role` | string | yes | The job title the user wants to be found for. max 200 chars |
| `years` | string | no | Optional. Years of experience, as a number. max 20 chars |
| `focus` | string | no | Optional. Their specialty or industry, e.g. "B2B SaaS onboarding". max 200 chars |
| `skills` | string | no | Optional. Main skills, comma separated. max 200 chars |
| `results` | string | no | Optional. One or two real results, one per line, with the numbers the user gave. max 600 chars |
| `audience` | string | no | Optional. Who they help, e.g. "early-stage startups". max 200 chars |
| `next` | string | no | Optional. What they want next, e.g. "open to product roles in London". max 200 chars |

## check_linkedin_headline

Use this when the user wants their existing LinkedIn headline reviewed. Check a LinkedIn headline: length against the 220-character limit, what shows in search results before the cut, whether it leads with a searchable job title, and buzzwords or vague claims to replace.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `headline` | string | yes | The headline as it reads now. max 400 chars |
| `role` | string | no | Optional. The job title the user wants to be found for. max 200 chars |
| `focus` | string | no | Optional. Their specialty or industry. max 200 chars |
| `skills` | string | no | Optional. Main skills, comma separated. max 200 chars |

## check_linkedin_about

Use this when the user wants their LinkedIn About or summary section reviewed. Check a LinkedIn About section: what shows before "see more" on a phone and on a computer, whether the opening says who they are, results with numbers, buzzwords, a clear next step, and the 2,600-character limit.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `about` | string | yes | The whole About section. max 6000 chars |
| `role` | string | no | Optional. The job title the user wants to be found for. max 200 chars |

## draft_cover_letter

Use this when the user wants a cover letter for a job. Draft a cover letter from the user's resume and the job posting with fixed rules: name, contact details and up to two results from the resume, the job title and top keywords from the posting. Facts that are missing show as [square-bracket] gaps for the user to fill, never as stand-ins. Returns the letter, the gaps and a checklist.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `resume_text` | string | no | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `job_description` | string | no | The full job posting as plain text, including its requirements (120–20,000 characters). For a link, call fetch_job_post first. max 20000 chars |
| `style` | classic \| direct \| career-change | no | classic (default), direct, or career-change. |
| `name` | string | no | Optional. Overrides the name read from the resume. max 200 chars |
| `email` | string | no | Optional. max 200 chars |
| `phone` | string | no | Optional. max 200 chars |
| `current_title` | string | no | Optional. The user's current or last job title. max 200 chars |
| `company` | string | no | Optional. The company they are applying to. max 200 chars |
| `role` | string | no | Optional. The job title they are applying for. max 200 chars |
| `hiring_manager` | string | no | Optional. The hiring manager's name, if known. max 200 chars |
| `results` | string | no | Optional. One or two real results, one per line. max 600 chars |
| `why` | string | no | Optional. Why this company, in the user's words. max 600 chars |

## draft_resignation_letter

Use this when the user wants to resign and needs a resignation letter or their last working day. Draft a short, professional resignation letter and work out the last working day from the notice period. Missing facts show as [square-bracket] gaps. Returns the letter, the last day and a checklist (notice stated, no complaints, length).

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `tone` | formal \| warm \| short | no | formal (default), warm or short. |
| `name` | string | no | Optional. The user's name. max 200 chars |
| `manager` | string | no | Optional. Their manager's name. max 200 chars |
| `company` | string | no | Optional. max 200 chars |
| `role` | string | no | Optional. Their job title. max 200 chars |
| `notice` | 1w \| 2w \| 4w | no | Notice period: 1w, 2w (default) or 4w. Use notice_days for anything else. |
| `notice_days` | integer | no | Optional. A notice period in days, instead of notice. |
| `working_days_only` | boolean | no | Count notice in working days (Monday to Friday). Default false: calendar days. |
| `date` | string | no | Optional. The day the letter is handed in, YYYY-MM-DD. Default today (UTC). |
| `reason` | none \| new-role \| relocation \| study | no | Optional. A one-line reason; none (default) gives no reason. |
| `offer_handover` | boolean | no | Offer to help hand over. Default true. |
| `thanks` | string | no | Optional. Something specific to thank them for. max 600 chars |

## interview_questions

Use this when the user is preparing for an interview and wants likely questions, for a specific job or in general. Interview questions to practise, each with what the interviewer is listening for, plus STAR answer tips. With a job_description, questions come from its skills and duties, along with what to research and questions to ask; with resume_text, from the user's own roles. Rule-based.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `job_description` | string | no | Optional. The job posting as plain text. max 20000 chars |
| `resume_text` | string | no | The whole resume as plain text, one heading, role or bullet per line. max 30000 chars |
| `kind` | all \| posting \| resume \| about \| behavioural \| role \| closing | no | Optional. One group: posting, resume, about, behavioural, role or closing. Default all. |
| `limit` | integer | no | How many questions. Default 12. |

## review_interview_answer (AI)

Use this when the user gives an answer to an interview question and wants feedback on it. Review the user's answer to an interview question: a rating, length and speaking time, STAR coverage for stories, filler words, specific checks, the follow-up an interviewer would likely ask, and a stronger version that keeps to the user's own facts. Part of the answer is drafted by an AI model (Gemma 4, with Llama 3.3 70B as a backup, on Cloudflare Workers AI) behind ATSPrep's guard, which drops any figure, name or tool the user's text doesn't contain. If the AI part is unavailable, the rule-based part still comes back and ai.message says why.

| Argument | Type | Required | Notes |
| --- | --- | --- | --- |
| `question` | string | yes | The interview question. max 400 chars |
| `answer` | string | yes | The user's answer, as they would say it. max 4000 chars |
| `kind` | story \| pitch \| plan \| number \| close | no | story (default: a past example, scored on STAR), pitch (tell me about yourself), plan (how would you…), number (salary or a figure) or close (questions for them). |
| `resume_text` | string | no | Optional. The resume, so the stronger answer can use real facts from it. max 30000 chars |


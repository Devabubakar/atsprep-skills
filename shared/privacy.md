# What ATSPrep does with your text

- No account and no sign-in. ATSPrep logs only each tool's name, whether it worked and how long it took, never the text.
- Resume and bullet scores use an open model: `check_resume`, `check_bullets`, `match_job`, `tailor_resume` and `improve_bullet` send each bullet, without your contact details, to DeepSeek V4.1 Flash (Gemma 4 as a backup) on Cloudflare Workers AI. ATSPrep keeps only its score labels, under a one-way hash of the line. If the model is down or a daily limit is reached, fixed rules score the line instead.
- Keyword scans, LinkedIn checks, action verbs, letter drafts and question lists run on fixed rules with no AI.
- Four tools also send text to an open model on Cloudflare Workers AI to draft wording: `improve_bullet` (DeepSeek V4.1 Flash, with Gemma 4 as a backup), and `tailor_resume`, `write_summary` and `review_interview_answer` (Gemma 4, with Llama 3.3 70B as a backup). That is resume lines without your contact details, the job post, the bullet, or the interview question and answer. Cloudflare does not use it to train models. Any AI line that adds a number, name or tool you didn't give is dropped.
- To keep within a daily AI limit, a one-way hash of the connecting IP address is counted for the rest of the day. When a limit is hit, the rule-based result still comes back.
- `fetch_job_post` reads the one public job page it is given. Some sites block it; then paste the post's text instead.
- Your assistant (Claude, ChatGPT, Codex, Copilot...) sees everything you share with it, under its own privacy terms.

Full policy: https://atsprep.com/privacy#mcp

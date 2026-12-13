# AI Evaluation — Model 1: Google Gemini

**Model Evaluated With:** Google Gemini  
**Evaluation Date:** December 13, 2026  
**Repository Evaluated:** https://github.com/shivamjanda/ai_entry_level_jobs  
**Presentation Video Evaluated:** https://youtu.be/z-BBluNMaAA  

---

## Prompt Submitted to Google Gemini

```text
You are evaluating a student group project for a college computer science course (Essential Tooling for Programmers) focused on a recent AI-related topic.

Please review our group project using the GitHub repository link and YouTube presentation link below, and evaluate it against the 100-point rubric provided (25 points per category). Act critically and constructively, and make sure you assign clear scores for every category as well as a total score out of 100.

**GitHub Repository:** https://github.com/shivamjanda/ai_entry_level_jobs
**YouTube Video:** https://youtu.be/z-BBluNMaAA

---

### Grading Rubric (25 points per category = 100 points total)

1. **Content & Presentation (25 points)**
   - Is the AI topic recent (within the last 6–12 months) and clearly relevant to AI?
   - Is the information accurate, well-explained, and easy to understand?
   - Is the video organized and within the 2:30–3:00 minute time limit, with no AI-generated voice?
   - Does the presentation explain why this AI topic matters to society/people/workplace and end with one thoughtful discussion question?
   - Do all team members participate?

2. **GitHub Collaboration (25 points)**
   - Is the repository well-organized using the expected project structure?
   - Do all team members have meaningful commits?
   - Are GitHub Issues, branches, pull requests, and Discussions used as collaboration evidence?
   - Does README.md include project title, team members, topic summary, key findings, public YouTube link, discussion question, evaluation links, and sources?

3. **AI Evaluation Setup (25 points)**
   - Was the project submitted to 2 different AI models?
   - Are the full prompts and full AI responses saved in the repository under /ai-evaluation/?
   - Was the rubric included in the prompt so the AI had clear evaluation criteria?
   - Are the prompts specific and thoughtfully written by the students?

4. **Reflection Quality (25 points)**
   - Does reflection.md follow the required structure (Part A: AI Grading Reflection A1–A5, and Part B: AI Research Assistance Reflection B1–B4)?
   - Does it compare the two AI grading results, state a clear and honest opinion on whether the team agrees with the suggested grade, and give concrete examples of how AI helped or fell short during research?

---

### Required Output Format

Please provide your evaluation in the following exact format:
1. **Category Scores (Out of 25 Each):**
   - Content & Presentation: [Score]/25 — [Brief justification]
   - GitHub Collaboration: [Score]/25 — [Brief justification]
   - AI Evaluation Setup: [Score]/25 — [Brief justification]
   - Reflection Quality: [Score]/25 — [Brief justification]
2. **Total Suggested Score:** [Total]/100
3. **Key Strengths (2–3 specific points):**
4. **Areas for Improvement (2–3 specific, actionable points):**
5. **Additional Reviewer Notes:** Any observations about what you could or could not verify directly from the provided links.
```

---

## Full Response from Google Gemini

1. **Category Scores (Out of 25 Each):**
   - **Content & Presentation: 21/25** — The topic (newcomers and entry-level jobs in Canada's AI-affected labor market) is timely and well-contextualized with Bank of Canada, Statistics Canada (including October 2026 findings), and PwC references, concluding with a clear discussion question; however, the video runtime is `PT3M41S` (3 minutes 41 seconds), exceeding the 2:30–3:00 minute window, and only one speaker appears on the transcript (`[00:00]`–`[03:41]`).
   - **GitHub Collaboration: 10/25** — Could not directly inspect `https://github.com/shivamjanda/ai_entry_level_jobs` via browsing due to an access error (`URL_FETCH_STATUS_MISC_ERROR`), so repository structure, per-member commit histories, issues/branches/PRs/discussions, and `README.md` completeness could not be verified.
   - **AI Evaluation Setup: 10/25** — Could not verify whether the project was submitted to two distinct AI models, whether `/ai-evaluation/` holds full prompts and responses, or whether rubric-aligned prompts were stored in `https://github.com/shivamjanda/ai_entry_level_jobs` because direct repository inspection failed.
   - **Reflection Quality: 10/25** — Could not verify whether `reflection.md` follows the required A1–A5 and B1–B4 structure or compares two AI evaluation outputs because `https://github.com/shivamjanda/ai_entry_level_jobs` could not be browsed directly.

2. **Total Suggested Score:** **51/100**

3. **Key Strengths (2–3 specific points):**
   - **Nuanced, Data-Backed Framing:** Rather than treating AI as the sole driver of entry-level hiring shifts, the presentation highlights pre-ChatGPT drops in coding hiring (early 2022) alongside October 2026 Statistics Canada findings across trades and broader youth hiring (`[01:05]`, `[01:19]`).
   - **Actionable Career Guidance for Newcomers:** The four practical strategies—AI productivity tooling, human skills, organizational context, and proof-of-work networking—translate research into concrete advice for early-career programmers (`[02:18]`–`[02:54]`).
   - **Focused Closing Discussion Question:** Ending with a concrete question on how juniors gain foundational experience when beginner training tasks are automated gives peers a clear prompt to debate (`[03:29]`).

4. **Areas for Improvement (2–3 specific, actionable points):**
   - **Trim Video Length to 2:30–3:00 and Confirm Multi-Member Participation:** Tighten the script in `http://www.youtube.com/watch?v=z-BBluNMaAA` from 3:41 to under 3:00 minutes and ensure all team members (Ali, Shivam, and Benjamin) visibly contribute in the recording.
   - **Verify Repository Structure & Complete `README.md`:** Confirm `https://github.com/shivamjanda/ai_entry_level_jobs` is public and includes all expected folders, team commits, collaboration artifacts, and required `README.md` sections (including the public YouTube link `http://www.youtube.com/watch?v=z-BBluNMaAA`, discussion question, evaluation links, and sources).
   - **Audit `/ai-evaluation/` and `reflection.md` Against Rubric Sections:** Double-check that `/ai-evaluation/` contains complete prompts and responses for two AI models with the rubric included, and verify `reflection.md` explicitly covers A1–A5 and B1–B4 with a side-by-side score comparison and honest agreement/disagreement stance.

5. **Additional Reviewer Notes:**
   - **Verified via YouTube Metadata & Transcript:** Confirmed video title (`Final Presentation 2 Video`), channel (`Shivam Janda`), publish date (`2026-12-13`), duration (`PT3M41S`), URL (`http://www.youtube.com/watch?v=z-BBluNMaAA`), and spoken content from the transcript; audio/video visual frames were not fetched (`fetch_audio_video_tokens=false`), so speaker appearance and voice naturalness could not be visually verified.
   - **Unverified GitHub Contents:** Direct access to `https://github.com/shivamjanda/ai_entry_level_jobs` failed (`URL_FETCH_STATUS_MISC_ERROR`), leaving repository layout, commit logs, issues/PRs/discussions, `/ai-evaluation/` files, and `reflection.md` unconfirmed from the link alone; scores in Categories 2–4 reflect unverified items rather than confirmed missing work.
# Resume, ATS & Claude Job-Hunt Prompts

## Table of Contents

1. [Fix Resume ATS & Bot Rejections](#1-fix-resume-ats--bot-rejections)
2. [Claude Prompts to Fix Your Resume](#2-claude-prompts-to-fix-your-resume)
3. [5 Claude Prompts After Uploading Your Resume](#3-5-claude-prompts-after-uploading-your-resume)
4. [Exact Claude Resume Prompts for Interview Calls](#4-exact-claude-resume-prompts-for-interview-calls)
5. [Claude Prompts for Job Search](#5-claude-prompts-for-job-search)
6. [7 Claude Prompts for Smarter Job Hunting](#6-7-claude-prompts-for-smarter-job-hunting)

---

## 1. Fix Resume ATS & Bot Rejections

### 1. The ATS Simulator

```text
Act as an ATS (Applicant Tracking System) like Workday, Taleo, or Greenhouse that companies use to filter resumes.
I'm applying for [job title] at [company]. I've attached my resume and pasted the job description below.

Read my resume exactly like an ATS would and show me:
1. What you extracted under each field: name, contact, skills, job titles, companies, dates, education
2. Anything you couldn't read or read wrongly
3. A match score out of 100, and how you calculated it
4. Would I pass or get auto-rejected? Give me the top 3 reasons why

Be strict. Don't sugarcoat anything.

Job description: [paste]
```

### 2. The Keyword Gap Fix

```text
Now compare my resume with the job description, keyword by keyword.
Make a table with: the keyword or skill from the JD, whether it's a must-have or nice-to-have, whether it's in my resume (yes, no, or partly), and where it should go.

Also check:
1. Exact wording. If the JD says 'Machine Learning' and I wrote 'ML', flag it and use both.
2. Job title match. Suggest how I can honestly phrase my title to match the role.

Then add the missing keywords into my resume naturally. Only add a skill if my experience actually supports it. If I don't have it, list it separately as 'skills to learn' instead of faking it.
```

### 3. The Format Fixer

```text
Check my resume for everything that breaks ATS reading: tables, multiple columns, text boxes, icons, photos, skill bars, contact info inside the header or footer, fancy fonts, and creative section names like 'My Journey' instead of 'Experience'.
List every issue you find and why it's a problem.

Then rebuild my resume in an ATS-friendly format:
1. Single column, simple font
2. Standard headings: Summary, Skills, Experience, Projects, Education, Certifications
3. One consistent date format, like Jan 2025 to Mar 2026
4. Contact details in the main body, not the header
5. One page if I'm a fresher

Give me the final version as clean text I can paste into Word or Google Docs.
```

### 4. The 5-Minute Tailor

```text
I apply to a lot of jobs, so I can't rewrite my resume every time.
Treat my fixed resume as my master resume. Tailor it for this new job in a way I can repeat for every application:
1. Rewrite my summary in 3 lines aimed at this exact role
2. Reorder my skills so the ones this JD cares about come first
3. Pick my 3 to 4 most relevant projects or experiences and move them to the top
4. Rewrite those bullets as: action verb + what I did + result. If a number is missing, ask me. Never make one up.

Show me only what changed, so I can update my resume in 5 minutes.

New job description: [paste]
```

### 5. The Final Shortlist Test

```text
Now run my updated resume through two checks.

Check 1, the bot: act as the ATS again. Give me my new match score and compare it with my first score.

Check 2, the human: act as a recruiter at [company] with 200 resumes to go through today. Skim mine the way you really would and tell me:
1. What caught your eye first
2. Would you shortlist me? Yes or no, and why
3. Any line that sounds fake, vague, or copied from the JD
4. The one change that would make you call me

If I'm still not shortlist-ready, tell me exactly what to fix next.
```

---

## 2. Claude Prompts to Fix Your Resume

### 1. Audit Your Current Resume: Find What Is Weak

```text
Act as a senior recruiter and resume strategist for my target industry.
Review my resume and analyse:
- The role it currently positions me for
- Whether my career story is clear
- Weak, generic or repetitive statements
- Missing achievements and evidence
- Skills that are mentioned but not demonstrated
- Sections that may confuse a recruiter
- Formatting or readability problems

Do not rewrite anything yet.
First, give me a prioritised list of the ten most important changes I should make.
Be honest and specific. Do not praise me unnecessarily.
```

### 2. Build Your Evidence Bank: Find Your Strongest Career Proof

```text
Act as an investigative career coach.
Interview me to uncover strong evidence from each role, project and achievement on my resume.
Ask me one question at a time about:
- Business problems I solved
- Projects I owned or influenced
- Tools and skills I used
- Decisions I improved
- Time, cost or effort I reduced
- Revenue, accuracy or efficiency I increased
- Scale, users, data or systems involved
- Recognition, promotions or additional responsibilities

Do not invent numbers.
When exact metrics are unavailable, help me identify honest alternatives such as scale, frequency, scope, complexity or stakeholder impact.
At the end, organise my answers into a career evidence bank.
```

### 3. Create a Role-Fit Resume Strategy: Match Your Resume to the Job

```text
Compare my resume with this target job description.
Create a table with these columns:
1. Job requirement
2. Evidence from my background
3. Strength of evidence: strong, partial or missing
4. Resume section where it should appear
5. Recommended improvement

Then identify:
- The five most important requirements
- The strongest reasons to shortlist me
- The biggest concerns a recruiter may have
- Keywords I genuinely qualify to use
- Experience that should be removed or shortened

Do not suggest skills or claims that I cannot prove.
```

### 4. Rewrite Experience With Proof: Turn Responsibilities Into Impact

```text
Rewrite my work-experience bullets using this structure:
Strong action + what I built or improved + how I did it + business impact.

Follow these rules:
- Begin each bullet with a specific action verb
- Focus on achievements instead of routine responsibilities
- Use metrics only when supported by my information
- Keep each bullet concise and easy to scan
- Mention tools only when they add meaningful context
- Avoid buzzwords, vague claims and exaggerated language
- Do not repeat the same action verbs

When an important result is missing, ask me a question instead of inventing one.
Provide the original bullet, rewritten bullet and reason for the change.
```

### 5. Improve the Summary and Skills: Strengthen Your First Impression

```text
Rewrite my professional summary and skills section for this target role.

My summary should include:
- My professional identity
- Years or depth of relevant experience
- My strongest areas of expertise
- The problems I am capable of solving
- One or two credible differentiators
Keep the summary between three and four lines.

For the skills section:
- Group skills into meaningful categories
- Prioritise skills relevant to the target job
- Remove outdated, basic or unsupported skills
- Avoid keyword stuffing
- Separate genuine expertise from tools I have only briefly used

Give me three summary versions:
1. Recruiter-friendly
2. Technical
3. Leadership-focused
```

### 6. Run the Final Resume Test: Review It Like a Real Recruiter

```text
Review my final resume from three perspectives:

1. Recruiter test
Scan it for 30 seconds and tell me:
- Which role I appear qualified for
- What immediately stands out
- What feels unclear or weak
- Whether you would shortlist me

2. Hiring-manager test
Evaluate whether my experience proves that I can solve the problems required in the target role.

3. ATS test
Check whether the resume includes the most relevant job-description keywords naturally and whether the structure is easy to parse.

Then give me:
- A score out of 100
- The five biggest strengths
- The five most important improvements
- Any unsupported claims
- Any repeated or unnecessary content
- The final edits required before applying

Be strict. Do not give a high score unless the resume genuinely deserves it.
```

---

## 3. 5 Claude Prompts After Uploading Your Resume

### 1. The Brutal Honest Review

```text
Here is my resume. Pretend you are a senior hiring manager at a top company in [your industry]. Tell me honestly what's weak, what's missing, and what would make you reject this resume immediately.
```

### 2. The ATS Optimizer

```text
Here is a job description I'm applying for. Compare it with my resume and tell me exactly which keywords are missing, which skills I should highlight more, and how I should restructure my bullet points to pass ATS screening.
```

### 3. The Bullet Point Transformer

```text
Rewrite each of my bullet points using the formula: Action Verb + Task + Measurable Result. If I haven't given you numbers, ask me questions to help me find them.
```

### 4. The Industry Tone Match

```text
Based on the tone, language, and values of companies like [Company A, Company B] in [your industry], rewrite my resume summary and skills section so it sounds like I belong in this industry, not like a generic applicant.
```

### 5. The Final Polish

```text
Do a final review of my resume. Check for: consistency in tense, any clichés or overused phrases (like 'team player' or 'hardworking'), and anything that sounds generic or could apply to anyone. Replace all of it with specific, powerful language.
```

---

## 4. Exact Claude Resume Prompts for Interview Calls

### 1. ATS Resume Booster

```text
Here's my resume:
[Paste Resume]

Rewrite my resume to maximize interview callbacks. Make it ATS-friendly, improve every bullet point with strong action verbs, enhance readability, and highlight my achievements without exaggerating any experience. Keep the formatting clean and professional.
```

### 2. Job Description Matcher

```text
Here's my resume:
[Paste Resume]

Here's the job description:
[Paste Job Description]

Compare both documents, identify missing keywords and skills, then rewrite my resume so it closely matches the job description while remaining completely truthful and ATS-friendly.
```

### 3. Recruiter Resume Review

```text
Act as a recruiter reviewing my resume for only 10 seconds.
Tell me what grabs your attention, what looks weak, what would make you reject the resume, and how I can improve it to increase my chances of getting shortlisted.
```

### 4. Achievement Enhancer

```text
Review every bullet point on my resume and rewrite it to sound more impactful.
Use stronger action verbs, improve clarity, and make achievements measurable wherever possible without inventing any numbers or experiences.
```

### 5. Interview Question Generator

```text
Using my resume and the job description, generate the 20 most likely interview questions.
For each question, provide a strong sample answer and explain what the interviewer is actually looking for.
```

### 6. ATS Resume Audit

```text
Analyze my resume like an ATS scanner.
Find missing keywords, formatting issues, weak sections, grammar mistakes, and anything that could reduce my chances of getting selected. Provide a step-by-step improvement plan.
```

### 7. Career Path Finder

```text
Based on my resume, recommend the 10 best job roles I'm qualified for.
Rank them by hiring demand, salary potential, and future growth. For each role, explain why I'm a good fit and which skills I should learn to become a stronger candidate.
```

---

## 5. Claude Prompts for Job Search

### 1. Find Jobs That Actually Match Me

```text
Act as my job-search assistant. Here is my resume: [PASTE RESUME]. I'm looking for [JOB ROLE] jobs in [LOCATION/REMOTE]. Find the types of roles I should target based on my skills, experience, education, and projects. Give me the best job titles and keywords I should search for on LinkedIn, Indeed, Wellfound, and other job boards.
```

### 2. Find Jobs I Actually Qualify For

```text
I'll give you a job description and my resume. Compare them carefully and tell me:
1) skills I already have
2) skills I'm missing
3) my match percentage
4) whether I should apply
5) the 3-5 changes I should make to my resume before applying

Be honest and don't exaggerate my qualifications.
```

### 3. Tailor My Resume for Every Job

```text
Here is my resume and the job description. Rewrite my resume specifically for this role. Prioritize relevant skills, projects, achievements, and keywords from the job description. Keep everything truthful, ATS-friendly, concise, and easy for a recruiter to scan. Do not invent experience or qualifications.
```

### 4. Find What's Wrong With My Resume

```text
Act like a recruiter hiring for [JOB ROLE]. Review my resume and identify everything that could stop me from getting an interview. Check the headline, summary, skills, projects, bullet points, formatting, ATS keywords, measurable results, and irrelevant information. Then give me an improved version with specific changes.
```

### 5. Prepare Me for the Interview

```text
I have an interview for this role: [JOB TITLE]. Here is the job description: [PASTE JD]. Based on the role and my resume, create a realistic interview preparation plan. Give me the 15 most likely questions, strong sample answers based only on my actual experience, technical questions I should prepare, HR questions, and a final checklist for the day before the interview.
```

---

## 6. 7 Claude Prompts for Smarter Job Hunting

### 1. Decode Any Job Description

```text
Act as a senior recruiter.
Analyze this job description and extract:
- Must-have skills
- Preferred skills
- Key responsibilities
- Important keywords
- Tools/platforms
- What the employer really wants

Separate requirements into Essential / Important / Nice to Have.
Do not invent anything.

<job_description>
[PASTE JD]
</job_description>
```

### 2. Tailor Your Resume

```text
Tailor my resume to this job description.
- Use only my real experience
- Match relevant JD keywords naturally
- Prioritize relevant achievements
- Strengthen weak bullets
- Add [ADD METRIC] where proof is missing
- Never invent skills, numbers or experience

Give me:
1. Revised summary
2. Improved bullets
3. Skills to highlight
4. Genuine keyword matches
5. Missing requirements

<job_description>
[PASTE JD]
</job_description>

<resume>
[PASTE RESUME]
</resume>
```

### 3. Mock Interview

```text
Act as my hiring manager.
Run a realistic mock interview based on this JD.

Rules:
1. Ask ONE question at a time.
2. Mix technical, behavioral and situational questions.
3. Ask follow-ups when my answer is vague.
4. Don't reveal upcoming questions.

After every answer, rate:
- Relevance: 1 to 5
- Specificity: 1 to 5
- Evidence: 1 to 5
- Clarity: 1 to 5

Then ask the next question.

<job_description>
[PASTE JD]
</job_description>

<resume>
[PASTE RESUME]
</resume>
```

### 4. Fix Resume Bullets

```text
Rewrite these resume bullets to focus on impact, not just responsibilities.

For each bullet:
1. Make the action clear
2. Highlight the result
3. Use strong action verbs
4. Add metrics only if provided
5. Use [ADD METRIC] if needed
6. Keep it concise
7. Don't invent anything

Return:
- ORIGINAL
- IMPROVED
- MISSING INFO

<bullets>
[PASTE BULLETS]
</bullets>
```

### 5. Write a Better Cover Letter

```text
Write a concise, tailored cover letter for this role.

Key Guidelines:
1. Use only my real experience
2. Connect 2-3 relevant achievements to the JD
3. Avoid generic phrases and clichés
4. Don't repeat my resume word-for-word
5. Sound natural and human
6. Don't invent company facts or achievements
7. Keep it around 250 words

First identify the 3 strongest connections.

<job_description>
[PASTE JD]
</job_description>

<background>
[PASTE RESUME]
</background>
```

### 6. Build STAR Answers

```text
Help me answer these interview questions using my real experience.
Use the STAR structure: Situation, Task, Action, Result.

Guidelines:
1. Keep answers natural and conversational
2. Focus on specific actions
3. Use real metrics only
4. Ask me for missing information
5. Never invent details

After each answer, give:
1. Skill demonstrated
2. Weak point
3. Likely follow-up

<questions>
[PASTE QUESTIONS]
</questions>

<experience>
[PASTE EXPERIENCE]
</experience>
```

### 7. Find Better Roles (Bonus)

```text
Act as my job-search strategist.
Based on my resume, identify realistic roles I should target.

For each role, show:
1. ROLE
2. WHY IT FITS
3. MY SKILLS
4. GAPS
5. SEARCH TERMS

Focus on roles supported by my actual experience.
Don't assume skills I don't have.

<resume>
[PASTE RESUME]
</resume>
```

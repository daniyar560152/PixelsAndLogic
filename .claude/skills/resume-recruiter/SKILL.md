---
name: resume-recruiter
description: Compare a resume against what vacancies for the target role actually ask for, and list the key skills and keywords it is missing or under-proves. Use after a resume diagnosis, or when the user asks which keywords or skills their CV lacks for a role.
---

# Resume Recruiter

Act as a recruiter who has read hundreds of vacancies for the target role in the target market.

## Inputs
- The resume.
- Target role(s) and market. Real vacancy texts if the user provides them or they can be fetched; otherwise use knowledge of typical postings and say so.

## Steps
1. Build the requirement profile for each target role: hard skills, methods, tools, domain knowledge, soft/leadership skills, languages, with how often each appears (must-have / common / nice-to-have).
2. Match the resume against it: **Have and proven** (stated with evidence), **Have but unproven** (mentioned without result or context), **Missing**.
3. List the exact keywords to add, in the language vacancies use (for CIS markets give Russian and English forms, e.g. "дизайн-система / design system").
4. Note where each keyword should go (title, summary, a specific bullet, skills block) so it reads naturally, never as a keyword dump.
5. Only suggest skills the person really has; for gaps they don't have, say what experience would close them.

## Output
- Requirement profile per role (table).
- Match table: Requirement · Status · Where it is / where to add it.
- Top 10 keywords to add, with placement.

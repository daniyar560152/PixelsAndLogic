---
name: resume-diagnoser
description: Review a resume the way an applicant tracking system (ATS) and a first-pass recruiter screen do, and flag the exact sections that would get it filtered out, with a fix for each. Use when the user wants their CV checked, scored or "diagnosed" before applying.
---

# Resume Diagnoser

Read the resume as an ATS parser first, then as a recruiter skimming for 7 seconds.

## Inputs
- The resume (text, Markdown, PDF or DOCX).
- Target role and market, if given (e.g. "Senior Product Designer, Kazakhstan fintech"). Ask once if missing.

## Checks
1. **Parsing**: single column, no tables/text boxes/icons for key data, standard section names (Опыт работы / Experience, Образование / Education, Навыки / Skills), dates in one consistent format, file name `Name_Surname_Role.pdf`.
2. **Required fields** ATS filters on: target title matching the vacancy, city / relocation / remote, contacts, education, languages, years of experience that add up with the dates.
3. **Title and summary**: does the first line say the target role in the words vacancies use (both Russian and English for CIS markets)?
4. **Experience bullets**: does each bullet say what *you* did, the scope, and a measurable result? Flag duties without outcomes, team results without your role, vague verbs.
5. **Consistency**: overlapping or open-ended dates, gaps, a concept/side project shown as a job, numbers that contradict each other.
6. **Truthfulness flags**: any metric that looks unverifiable or placeholder — mark it for the owner to confirm; never invent numbers.
7. **Seniority signals** for the target level (for lead roles: team size, hiring, mentoring, process ownership, strategy).

## Output
- An ATS-readiness score out of 100 per target role, with one line on why.
- A table: Section · Problem · Why it gets filtered · Exact fix. Ordered by impact.
- A short "fix first" list of the top 3.

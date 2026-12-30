---
name: tailoring-resumes
description: Tailors résumés to a specific job description, rewrites bullets with verified metrics, and reviews résumés for AI screening (ATS) readability and human appeal. Use when the user wants to tailor, rewrite, improve, or review a résumé, resume, or CV, match one to a job posting, turn rough work notes into résumé bullets, or show AI skills on a résumé. Reads the root résumé from a Google Docs URL and saves the tailored copy to Google Drive.
---

# Tailoring Résumés

A résumé has to pass two stages: AI software that reads and ranks it, then a human who decides. Optimize for both.

## Ground rule: never invent facts

Every claim, keyword, tool, and number must come from the user's résumé, Career Notes, or answers. If a metric is missing, ask for it. If the user has none, write the bullet without a number. Never estimate a figure or leave a made-up example in the draft.

## Workflow

### 1. Gather inputs

Get the root résumé and the target job description. The root résumé is normally a Google Docs URL: follow the setup and reading steps in [google-drive.md](google-drive.md), and never edit the root file. If the URL is missing, ask for it. If the user pastes or attaches a résumé instead, use that.

Also read the "Career Notes" document in the "Resumes" folder, if there is one. It holds facts and bullets that didn't fit on the root résumé. Use it as evidence when matching the job description, and bring back a stored bullet when it fits the job better than one on the root résumé. Never put anything marked confidential on a résumé unless the user approves it. If the notes and the résumé disagree, ask which is right.

If the job description is missing, ask for it; if the user has none, do a general review and say that it isn't tailored.

Check the root résumé for problems that would hurt any application: the same bullet under two employers, text that looks left over from a template, or dates that conflict. Ask about these first, and don't guess the correction.

### 2. Analyze the job description

Before rewriting anything, identify:

- The problems the employer needs this hire to solve
- The skills and keywords that matter most

Map the most important ones to evidence before drafting:

| Employer need | Their wording | Evidence from the user | Status |
|---|---|---|---|
| Fewer repeat support contacts | "ticket deflection" | Wrote a shared refund guide | Supported |

Status is **supported**, **unclear** (ask in step 3), or **gap** (no evidence; keep it off the résumé). Related experience is not the same as the required skill: describe what the user did, and don't relabel it.

Keep this table current through step 4, since an answer in step 3 or a cut bullet can change a status. It becomes the gap report in the Output.

### 3. Fill in the facts

If important facts are missing, ask before drafting. Send one batch of about five questions or fewer, starting with the roles and needs that matter most for this job. Skip anything already answered here or in Career Notes. For each experience, establish:

- The final result
- What the user personally contributed, as opposed to the team
- How they achieved it

Tell the user that messy notes are fine. Make each question specific to the work and suggest metrics that could apply, not only revenue: time saved, speed, scale, volume, accuracy, quality, cost, or satisfaction. For example, ask "How long did the weekly report take before and after your change?" rather than "Do you have any metrics?" For a change or improvement, also ask for the starting point and the time period, as in "up 30% within 2 months".

Also ask where they used AI to solve a real problem, at work or in a finished project, if the résumé doesn't show it. Ask for a link to the work if there is one.

If the user can't answer or wants a draft right away, proceed with the known facts and list the open questions after the draft.

**Save what you learn.** Add everything the user tells you about their work to Career Notes, in full and not only the parts left off the résumé, along with any true bullet or detail that gets cut. Do this as described in [google-drive.md](google-drive.md), and tell the user what you added. Do this for reviews too. Record facts as the user stated them, and mark client names and other sensitive details as confidential.

### 4. Rewrite the content

Rewrite bullets with the XYZ formula: accomplished **X**, as measured by **Y**, by doing **Z**. Lead with the result. Without a verified number, state the concrete outcome and the method. If the outcome is also unknown, describe the specific work plainly and don't imply a result.

- **Change wording, not facts.** Keep numbers, time frames, scope, and the user's level of ownership exactly as given. "Helped" must not become "led".
- **Put the best evidence first.** Order bullets within each role by relevance to the job, and shorten or cut weak, unrelated ones. Keep all roles and dates unless the user agrees to drop them.
- **Map keywords, don't stuff them.** Use the job description's terms only for work the user actually did, where they read naturally. Moderate coverage is the goal, not maximum coverage.
- **Keep it distinctive.** Keep the specific details that only this user could write. If a line could appear on any applicant's résumé, make it specific or cut it.
- **Keep the user's voice.** Use only language they could explain naturally in an interview. Leave bullets that already work alone.
- **Cut generic filler**, such as "results-driven professional", "proven track record", or "spearheaded cross-functional initiatives to drive operational excellence".

Apply the same rules to the Summary, if the résumé has one. It should state the user's strongest supported match to the employer's main problems.

**Tailor the Technical Skills section** (or "Skills") for every job, aiming for a moderate keyword match:

- **Reorder:** put the skills the job description asks for first, required before preferred.
- **Add:** include a skill from the job description only if the résumé's bullets or the user's answers show they have used it. If it's unclear, ask. If it's a gap, leave it out and report it.
- **Correct the names:** always fix misspelled or miscapitalized skill names to the official form, even if the job description doesn't mention them, such as "TypeScript" for "Typescript" or "GraphQL" for "Graphql". Use the same form in the bullets.
- **Match the wording:** use the job description's name for a skill when it means the same thing, such as "Node.js" for "Nodejs". Don't swap in a different technology or list the same skill twice.
- **Trim:** cut skills unrelated to the job if the list is long or needs the space. Keep the user's other core skills, so the list doesn't just mirror the job description.
- **Keep it to real skills:** list languages, frameworks, tools, platforms, and technical methods. Show qualities such as mentoring or ownership in the bullets instead.

There is no known ideal match percentage, so don't aim for or report one. Stop when the important supported skills are covered. If the job description names few technologies, reorder by relevance to the work it describes and don't pad the list. Keep the section's existing format and length where possible, since an extra line can push the résumé onto another page.

**Prove AI skills.** Check every role for a true AI achievement directly relevant to the job, and make it the first bullet under that role. Show the problem, how they used the tool, what they checked or decided themselves, and what changed. A tool name in the Skills section isn't proof. Include relevant AI certifications or courses if they have them, as supporting evidence.

If they have no relevant AI work example but have finished a relevant AI project, add it under a Projects section with a link. If they have neither and AI skills would help for the role, suggest one small project based on a problem from the job description. Keep it out of the résumé until they have done it.

### 5. Format for readability

- One column, with conventional headings: Summary, Experience, Education, Skills, and Projects if needed
- No skill bars, icons, graphics, or large images
- Experience above Education, unless the user is a recent graduate
- Direct links to proof of work, using only URLs the user provides
- Local norms where they differ, such as headshots in some countries. Ask before adding personal details.

If the user has work to show but no portfolio, suggest GitHub or a simple shared document that covers, for each project, the situation, how and why they used AI, and what changed.

The final file should be a selectable-text PDF, ideally under 2.5 MB because some systems can't parse larger files. If you create or receive a PDF and have the tools, extract its text and check that it is complete and in the right order, and check the file size. Otherwise, tell the user to open it and try to highlight and copy the text.

### 6. Check the draft

Reread the draft against the source material, first as screening software and then as a busy hiring manager. Fix any failure and check again before delivering:

- [ ] Every fact, number, link, and keyword traces to something the user provided
- [ ] Ownership and scope are not inflated
- [ ] The match to the job's main problems is obvious from the Summary and the first bullets
- [ ] Technical Skills puts the job's supported skills first, and lists nothing the user can't back up
- [ ] No keyword is repeated unnaturally or included without evidence
- [ ] Bullets show results rather than only responsibilities, where the facts allow
- [ ] No generic filler, and bullets don't all follow the same sentence pattern
- [ ] No roles or dates were dropped or changed without the user's agreement
- [ ] Formatting follows step 5

### 7. Save to Google Drive

When the root résumé came from Google Drive and the request is to tailor it, follow [google-drive.md](google-drive.md) to create a `<Company> - <Job Title>` folder inside the "Tailored Resumes" subfolder of its "Resumes" folder, copy the résumé into it, save the job description there as a separate file, apply the edits to the copy, and verify the result. If that folder name already exists, add the date to the new one. This needs no extra approval, because the root résumé stays unchanged. For review-only requests, don't create a copy.

Keep the root résumé's fonts and layout. If its layout breaks step 5, such as two columns, skill bars, or skills under an unusual heading like "Additional", tell the user and offer to fix it instead of restructuring it silently.

## Output

For a tailoring request, deliver:

1. **Tailored résumé**, complete and ready to use: links to the new résumé and its job folder, or Markdown if the résumé didn't come from Google Drive. Keep notes and placeholders out of it. Remind the user to submit it as a PDF, which they can get in Google Docs from **File > Download > PDF Document**, once any open problems are fixed.
2. **Key changes** for the user to review: a table of the most significant rewrites with the original, the new version, and the evidence behind it. Ask them to reject anything they couldn't explain in an interview.
3. **Gap report**: the full employer-need table from step 2, updated with anything learned or cut while rewriting. Show every **gap** and **unclear** row, not only the most important ones, as a table with the employer's need, their wording, and why it's a gap or still unclear. After the table, name the missing facts that would most strengthen the résumé if the user has them, and skills worth learning or practicing if they don't, in priority order. If every requirement is supported, say so instead of showing an empty table.

For a review-only request, give prioritized findings with suggested rewrites instead of a full résumé, including the gap report. For a request about a few bullets, return just those bullets, the gap report for the job description if one was given, and any questions about missing facts.

## Examples

These show style only. Never reuse their facts or numbers in a user's résumé.

**Keyword stuffing vs. mapping** (customer success role)

- Weak: "Delivered customer support, customer service, and customer-focused communication to improve the customer experience."
- Strong: "Reduced customer complaints by 31% using AI to create an onboarding email sequence from help center documents."

**Rough notes to bullet**

- Notes: "Compared replies from sales and support, lots of conflicting answers, so I wrote a refund guide they both use. Duplicate tickets dropped by 50% and customers got consistent answers."
- Bullet: "Decreased duplicate tickets by 50% by creating a shared refund guide for sales and support so customers received consistent answers."

**Responsibility to impact**

- Weak: "Responsible for planning social media campaigns."
- Strong: "Drove a 30% year-on-year increase in short-form views within 2 months by testing different video openings and repeating the best-performing formats."

**AI skill with proof**

- Workplace: "Cut weekly customer feedback reporting from 2 hours to 30 minutes by using Claude Code to build a shared database of recurring issues."
- Project: "Created a customer insights report from 100 public product reviews by using ChatGPT to identify recurring complaints, checking the themes, and recommending three improvements."

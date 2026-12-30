# Skills

Agent skills for [Claude Code](https://code.claude.com/docs/en/skills).

| Skill | What it does |
|---|---|
| [tailoring-resumes](#tailoring-resumes) | Tailors your résumé to a job description and saves the result as a new Google Doc or Word file |

## Install

You need [Claude Code](https://code.claude.com/docs) and Git. Each skill lists its own extra prerequisites below.

```bash
git clone https://github.com/manojuppala/skills.git
cd skills
mkdir -p ~/.claude/skills
cp -R tailoring-resumes ~/.claude/skills/
```

Start a new Claude Code session to load the skill. After pulling updates, run the `cp` command again.

## tailoring-resumes

Reads your root résumé from Google Drive, matches it to a job description, and saves a tailored copy. Your root résumé is never edited, and the skill is told never to invent facts or numbers. It asks you when something important is missing.

### Prerequisites

- A Google account with your résumé in Google Drive, as a Google Doc or `.docx` file
- [Node.js](https://nodejs.org/) 22 or later
- Google's official [Workspace CLI](https://developers.google.com/workspace/guides/workspace-cli), `gwscli`
- Python 3, only if your résumé is a `.docx` file

**1. Arrange your Drive folder.** The skill creates `Tailored Resumes` if it doesn't exist. It also keeps a private `Career Notes` document with facts that don't fit on your root résumé, and uses it to tailor later applications.

```
Resumes/
├── <your root résumé>
├── Career Notes
└── Tailored Resumes/
```

**2. Install the CLI.**

```bash
npm install -g @googleworkspace/gwscli
```

**3. Create a sign-in client.** Open Google's [personal setup page](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true), keep the preselected options, and download the JSON file. It contains a secret, so never commit or share it.

**4. Register the client and sign in.**

```bash
gwscli auth setup --oauth_client_file="/path/to/client_secret.json"
gwscli auth login drive docs
gwscli auth status
```

`gwscli` sends usage data to Google by default. To turn that off, run `gwscli logging off`.

### Sample prompt

Paste the whole job posting, and always link to your root résumé rather than a tailored copy.

```
/tailoring-resumes
Tailor my résumé for this job.

Résumé: https://docs.google.com/document/d/<your-document-id>/edit

Company: <company>
Role: <role>

Job description:
<paste the full job description>
```

Other things you can ask:

```
/tailoring-resumes
Review my résumé and suggest improvements. Don't create a copy.

Résumé: https://docs.google.com/document/d/<your-document-id>/edit
```

```
/tailoring-resumes
Turn these rough notes into résumé bullets:
<what you did, how you did it, and what changed>
```

### What you get

- A new folder for each job, with the date added if that name already exists:

  ```
  Tailored Resumes/
  └── <Company> - <Job Title>/
      ├── <First>_<Last>_Resume - <Company> - <Job Title>
      └── Job Description - <Company> - <Job Title>
  ```

- The full job description saved as its own file, in case the posting is taken down
- A table of the key changes to review
- Gaps against the job description, and questions that would strengthen the résumé

Check every change before you apply, and remove anything you couldn't explain in an interview. To submit it, download it from Google Docs with **File > Download > PDF Document**.

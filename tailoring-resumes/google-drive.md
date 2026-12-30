# Reading and saving résumés in Google Drive

Uses Google's official Workspace CLI, `gwscli`. The root résumé is read-only: tailored files go to a new folder for that job inside "Tailored Resumes", and new facts go to "Career Notes".

```
Resumes/
├── <root résumé>
├── Career Notes
└── Tailored Resumes/
    └── <Company> - <Job Title>/
        ├── <First>_<Last>_Resume - <Company> - <Job Title>
        └── Job Description - <Company> - <Job Title>
```

## Contents

- Setup
- Read the root résumé
- Read and update Career Notes
- Create the job folder and tailored copy
- Save the job description
- Edit a Google Doc
- Edit a Word file
- Verify

## Setup

1. Run `gwscli version`. If it's missing, install it with `npm install -g @googleworkspace/gwscli` (needs Node.js 22 or later).
2. Run `gwscli auth status`. If no user is signed in, ask the user to do this in their own terminal. Don't run these commands yourself, because they wait for input:
   - First time: create a Desktop OAuth client with **Use this client for an AI-powered agent** selected. The [personal mode setup page](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true) does this and enables the required services. Download the JSON file, then run `gwscli auth setup --oauth_client_file=/path/to/client_secret.json`.
   - Then: `gwscli auth login drive docs`
3. Make a temporary working directory and `cd` into it.

Never print or read credential files. Check every call: a non-zero exit code means it failed, and the output is either JSON with `"isError": true` or a plain `Error:` message. There is no dry-run option, so check IDs before each write. If a flag is rejected, run the command with `--help`, or with `--schema` for its output fields.

If a command pauses and asks for approval, show the user the question and pass back their choice. Never approve on their behalf.

## Read the root résumé

The file ID is the part of the URL between `/d/` and the next `/`.

```bash
gwscli drive get_file_metadata --fileId="ROOT_ID" --excludeContentSnippets
```

Keep `title`, `parentId` (the "Resumes" folder ID), and `modifiedTime`. If `parentId` is missing, the account can't see the folder: ask the user for the folder URL.

A `docs.google.com/document` URL can point to either file type, so check `mimeType`:

| `mimeType` | Type | Read it with |
|---|---|---|
| `application/vnd.google-apps.document` | Google Doc | `gwscli docs read_doc --documentId="ROOT_ID"` |
| `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | Word (.docx) | `gwscli drive download_file_content --fileId="ROOT_ID" --destinationPath="./root.docx"` |

For any other type, stop and ask the user for a Google Doc or .docx version.

## Read and update Career Notes

"Career Notes" is a private Google Doc with the user's full record of facts, including details left off the root résumé. Find it, then read it with `gwscli docs read_doc`:

```bash
gwscli drive search_files --excludeContentSnippets --query="title = 'Career Notes' and parentId = 'RESUMES_FOLDER_ID'"
```

If there is none and there are facts to save, write them to `career-notes.md`, with a section for each employer, and create it. Drive converts it to a Google Doc:

```bash
gwscli drive create_file --title="Career Notes" --parentId="RESUMES_FOLDER_ID" --filePath="./career-notes.md" --contentMimeType="text/markdown"
```

To add facts, use `gwscli docs update_doc` as in "Edit a Google Doc". Insert them under the right employer with `insertText`, and skip facts already there. Only add to the notes: don't delete or reword what's there unless the user corrects it. Read the document back to confirm the change.

Keep these notes private. Never share the document, copy it into a job folder, or save its contents in a code repository.

## Create the job folder and tailored copy

Do this only after the draft passes the checks in SKILL.md. Take the company and job title from the request or the job description, and ask if either is unclear.

1. Find the "Tailored Resumes" folder:

```bash
gwscli drive search_files --excludeContentSnippets --query="title = 'Tailored Resumes' and parentId = 'RESUMES_FOLDER_ID' and mimeType = 'application/vnd.google-apps.folder'"
```

If there is more than one match, ask which to use. If there is none, create it and tell the user:

```bash
gwscli drive create_file --title="Tailored Resumes" --parentId="RESUMES_FOLDER_ID" --contentMimeType="application/vnd.google-apps.folder"
```

2. List the job folders already in it:

```bash
gwscli drive search_files --excludeContentSnippets --query="parentId = 'TAILORED_FOLDER_ID' and mimeType = 'application/vnd.google-apps.folder'"
```

If a search returns `nextPageToken`, fetch the next page with `--pageToken`, until a page comes back empty or without a token.

3. Create a new folder named `<Company> - <Job Title>`. If that name is taken, ignoring case, add today's date: `<Company> - <Job Title> - YYYY-MM-DD`. If that is taken too, add a number, such as `(2)`. Never add to or overwrite an earlier job's folder unless asked. If the user is only revising a résumé made earlier in this conversation, edit that copy instead of creating another folder.

```bash
gwscli drive create_file --title="JOB_FOLDER_NAME" --parentId="TAILORED_FOLDER_ID" --contentMimeType="application/vnd.google-apps.folder"
```

Use the returned `id` as `JOB_FOLDER_ID`.

4. Copy the root résumé into the job folder, which keeps its file type and formatting. Name it `<First>_<Last>_Resume - <Company> - <Job Title>`, using the full name at the top of the résumé in normal capitalization, whatever the root file is called. For example, "JANE DOE" becomes `Jane_Doe_Resume - Acme - Data Engineer`. For a Word file, keep the `.docx` extension at the end of the name.

```bash
gwscli drive copy_file --fileId="ROOT_ID" --title="RESUME_NAME" --parentId="JOB_FOLDER_ID"
```

Check that the returned `parentId` is `JOB_FOLDER_ID`. Use the returned `id` as `COPY_ID` in every write below. Before each write, confirm that it isn't `ROOT_ID`.

If creating a folder or file fails with a permission error, stop and show the user the error. `gwscli auth login drive` grants write access only through the `drive.file` scope, which may not cover folders and files made outside the CLI. The user can instead supply a token with the full `https://www.googleapis.com/auth/drive` and `https://www.googleapis.com/auth/documents` scopes in `GWSCLI_OAUTH_TOKEN`. Don't save the résumé somewhere else unless they agree.

## Save the job description

Save the job description as its own file in the job folder, separate from the résumé, so the user still has it if the posting is taken down. Use the full original text without summarizing or rewording it. At the top, add the company, the job title, the date saved, and the posting's URL if the user gave one. Match the root résumé's file type.

For a Google Doc, write the text to `job-description.txt`. Drive converts it on upload:

```bash
gwscli drive create_file --title="Job Description - COMPANY - JOB_TITLE" --parentId="JOB_FOLDER_ID" --filePath="./job-description.txt" --contentMimeType="text/plain"
```

For a Word file, create `job-description.docx` with `python-docx` (see "Edit a Word file" for installing it), then upload it without conversion:

```bash
gwscli drive create_file --title="Job Description - COMPANY - JOB_TITLE.docx" --parentId="JOB_FOLDER_ID" --filePath="./job-description.docx" --contentMimeType="application/vnd.openxmlformats-officedocument.wordprocessingml.document" --disableConversionToGoogleType
```

Check that the returned `mimeType` is the expected type and `parentId` is `JOB_FOLDER_ID`.

## Edit a Google Doc

Prefer `replaceAllText`, one request per changed bullet or line, using its full original text so that it matches exactly once. Write the requests to `requests.jsonl`, one JSON object per line:

```json
{"replaceAllText": {"containsText": {"text": "Full original bullet", "matchCase": true}, "replaceText": "Rewritten bullet"}}
```

Pass each line as its own `--requests` flag. They apply in order, and if one is invalid, none are applied:

```bash
args=()
while IFS= read -r line || [ -n "$line" ]; do args+=(--requests "$line"); done < requests.jsonl
gwscli docs update_doc --documentId="COPY_ID" "${args[@]}"
```

- Each reply should show `occurrencesChanged: 1`. A missing value or 0 means the text didn't match; more than 1 means it changed somewhere unintended.
- A match can't span paragraphs. To reorder bullets, replace the text of each one in place.
- To add a bullet, use `insertText` with `"\nNew bullet"` at the end of an existing bullet, just before its newline.
- To remove a bullet, use `deleteContentRange` over its whole paragraph.
- For index-based edits, get the copy's current indexes first and work from the highest index to the lowest. If the document has several tabs, include `tabId` in each location and range.
- If a line mixes formatting, such as a bold title beside a plain date, replace only the part that changes.

## Edit a Word file

Edit `root.docx` locally with `python-docx`, then upload the result over the copy. If the package is missing, install it in the working directory:

```bash
python3 -m venv .venv && .venv/bin/pip install python-docx
```

- Edit the text of existing runs, not `paragraph.text`, which discards formatting within the line. Put the new text in the first run of the changed section and empty the others.
- `document.paragraphs` skips tables, headers, and footers, and `paragraph.runs` skips hyperlinks. Check those separately.
- To add a bullet, deep-copy an existing bullet's paragraph XML and change its text, so the list style carries over.
- Save as `tailored.docx`, reopen it, and check the text before uploading.

```bash
gwscli drive upload_file_revision --fileId="COPY_ID" --filePath="./tailored.docx" --contentMimeType="application/vnd.openxmlformats-officedocument.wordprocessingml.document"
```

## Verify

1. Read the copy back from Drive and compare it with the checked draft: every edit is present, and nothing else changed.
2. For a Google Doc, export a PDF and check the layout, page count, and selectable text. If the edits pushed it onto an extra page, tighten the wording.

```bash
gwscli drive download_file_content --fileId="COPY_ID" --exportMimeType="application/pdf" --destinationPath="./tailored.pdf"
```

   `--exportMimeType` is ignored for Word files. Convert `tailored.docx` with LibreOffice if it's installed; otherwise ask the user to check the layout.

3. Read the job description file back and confirm the text is complete, from the first line to the last.
4. Get the root résumé's `modifiedTime` again and confirm it hasn't changed.
5. Delete the temporary working directory, since it holds personal data.
6. Give the user the `viewUrl` of the résumé and the job folder, which `get_file_metadata` also returns.

If an edit fails partway, fix the same copy instead of creating another one.

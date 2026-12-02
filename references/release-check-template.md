# Copyable preflight report

**Project:** <user-confirmed name or unknown>  
**Delivery:** <source/export/unknown>  
**Reviewed:** <actual provided material>  
**Not reviewed:** <missing evidence and runtime checks>

| Check | Result | Evidence | Next action |
| --- | --- | --- | --- |
| Empty deliverable | Finding / No issue seen / Not verified | Actual supplied location | Specific non-destructive action |
| Obvious unfinished content | | | |
| Local references | | | |
| Basic page metadata | | | |
| Deliverable coverage | | | |
| Run or handoff instructions | | | |
| Deployment exclusions | | | |

## Fictional example

Input: The user plans to deliver a static portfolio. They share a **partial** file list: `index.html` (420 bytes), `about.html` (0 bytes), `images/logo.png` (600 bytes). They paste `<title>TODO</title><img src="images/hero.png">`. They have not shared the full folder or their client brief.

Expected distinction: 

- **Finding:** `about.html` is empty according to the manifest. Ask whether it is an agreed deliverable and requires actual content.
- **Finding:** The provided title is an obvious placeholder in a page title. Suggest replacing it with the intended title.
- **Not verified:** The hero image is not listed; a partial list cannot establish a missing file. Ask for the relevant export manifest or an authorized manual check.
- **Not verified:** Client requirements, generated metadata, website behavior, and deployment are not supplied. Do not call them passed or failed.

The example is synthetic, not a customer testimonial or a claim of successful software testing.

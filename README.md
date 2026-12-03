# AI Project Release Check Lite

**A free, evidence-based preflight checklist for AI-built websites.**

AI says a website is finished. What does the evidence actually show? This lightweight Agent Skill helps Vibe Coding builders and freelancers review a sanitized file list, static HTML/CSS snippets, or a handoff brief before sending a site to a client.

- Flag evidenced empty files, obvious unfinished content and static page metadata problems.
- Separate actual findings from things that still need manual verification.
- Create a copyable preflight checklist and compare supplied evidence after a fix.
- No executable scripts, external requests, automatic scanning or deployment. It is not a security audit or functional test.

**Want to check a whole project folder instead?** [Get AI Build Handoff Check ($9.99 one-time)](https://lawrencelu.gumroad.com/l/ai-build-handoff-check?utm_source=github&utm_medium=readme&utm_campaign=release-check-lite), the separate commercial edition with a local static checker, HTML reports and baseline rechecks. The free Lite skill below works independently.

## Free field guides

- [Website launch checklist](https://fatfatstudio.com/guides/website-launch-checklist) — 24 manual checks, an interactive list, a printable PDF and a Markdown handoff record.
- [Using a review skill with Claude Code and Codex](https://fatfatstudio.com/guides/claude-code-codex-skills) — documented skill setup and a fictional evidence-based review example.
- [A website handoff report and recheck](https://fatfatstudio.com/guides/ai-website-handoff-report-example) — inspect the actual outputs of a fictional test project; see why zero findings is not the same as acceptance.
- [Compare the free and commercial editions](https://fatfatstudio.com/products/ai-build-handoff-check) — scope, requirements, sample reports and limitations.

All three guides can be used without buying anything.

## Install

For compatible Agent Skills clients, the open-source [skills CLI](https://github.com/vercel-labs/skills) can install from this public repository:

```sh
npx skills add lawrencelu520-ai/ai-project-release-check-lite --skill ai-project-release-check-lite
```

Alternatively, download this repository and copy its `SKILL.md` and `references/` into a folder named `ai-project-release-check-lite` in your client's documented skills directory. Follow your client's instructions rather than granting broad access or disabling safeguards.

## Example request

> Use AI Project Release Check Lite to review this sanitized file manifest and HTML excerpt before client handoff. Separate verified findings from things I still need to check. Do not run or change anything.

See the [fictional example and report template](references/release-check-template.md). Do not share credentials or confidential client material with a model.

## Free and commercial editions

| | Free Lite (this repository) | AI Build Handoff Check — commercial edition |
| --- | --- | --- |
| Input | Supplied sanitized snippets and lists | Authorized local project folder and optional confirmed deliverable checklist |
| Checks | Evidence-based manual review | Bundled local Node.js static checker |
| Output | Copyable text checklist | HTML report, printable handoff summary, CSV and JSON |
| Recheck | Compare supplied evidence | Compare script-generated baselines |
| License | MIT | Separate commercial-use license |

The free skill works independently; buying anything is optional. The commercial tool is primarily for static HTML/CSS sites and exported static folders. It requires Node.js and local folder access, is read-only for the checked folder, and does not run the site or perform a security audit. The product page lists its actual compatibility and limitations.

[View AI Build Handoff Check on Gumroad](https://lawrencelu.gumroad.com/l/ai-build-handoff-check?utm_source=github&utm_medium=readme&utm_campaign=release-check-lite) · $9.99 one-time at the time of publication.

## License and feedback

MIT — see [LICENSE](LICENSE) and [third-party notices](references/THIRD_PARTY_NOTICES.md). This license covers this community edition only; separately licensed commercial files are not distributed here.

If you report a problem in Issues, use a small fictional or fully sanitized example rather than sharing private project files. Please describe what you expected and what was returned.

Made by FatFat Studio.

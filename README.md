# Codex Job Search Workflow

A reusable Codex skill for finding research and engineering roles, verifying official listings, de-duplicating openings, and reconciling application status. Includes a prompt for scheduled runs. Read-only by default; nothing runs when you clone the repo.

## Quick start

1. Clone the repository and open it as a Codex workspace. The skill lives at [`.agents/skills/job-search-workflow/SKILL.md`](.agents/skills/job-search-workflow/SKILL.md). To reuse it in another workspace, copy the entire skill directory into that workspace's `.agents/skills/`. See the [Codex skills guide](https://developers.openai.com/codex/skills).
2. Copy [`settings.example.yml`](settings.example.yml) to `settings.local.yml`. Set your role filters and regions. Keep the local settings and pipeline state out of Git.
3. Try a dry run. In Codex, enter:

   > $job-search-workflow Use settings.example.yml and examples/dry-run.md. Audit the synthetic leads and return the incremental report without browsing or taking external actions.

4. For live discovery, connect only the sources needed for this run. For a scheduled run, adapt [`prompts/daily-job-search.md`](prompts/daily-job-search.md) in your scheduler. Begin read-only and verify one run before relying on the schedule.

The workflow is instruction-based, not a hosted service or a GitHub Actions bot. It does not bundle connector credentials, a CV, a contact list, applicant data, or any automatic submission or outreach.

## CV editing skill

Use [`$cv-and-website-sync`](.agents/skills/cv-and-website-sync/SKILL.md) to tailor a CV to a role, manage shared LaTeX variants, and verify the rendered PDF. It does not publish or send the CV. Example prompt: `$cv-and-website-sync Tailor a private copy of my CV to this job description. Keep the base version unchanged and flag unverified claims.`

## Contributors

- [@Yiminnn](https://github.com/Yiminnn)

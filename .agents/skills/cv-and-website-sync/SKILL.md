---
name: cv-and-website-sync
description: Edit or tailor a CV, maintain role-specific resume variants, and verify source and PDF consistency. Use for CV wording, research or publication updates, and CV-to-website synchronization when explicitly requested.
---

# CV editing and release checks

1. **Identify the deliverable.** Establish which CV, role variant, or website surface needs to change. Identify the editable source, build command, output, active variants, and any source-to-site transcription from the current repo. Keep the base CV and previous application copies intact when tailoring for a role. Leave the site and shared PDFs alone unless updating them is in scope.
2. **Verify facts before editing.** Use the CV, the user's supplied corrections, and primary sources to check titles, author order, dates, venues, links, and contribution claims. A submission, preprint, acceptance, and published paper are distinct. Do not turn a team result into an individual achievement, make up a metric, or guess at conflicting facts. Flag unresolved conflicts and proceed with independent changes.
3. **Edit the source, not the rendered PDF.** For a role, map requirements to evidenced achievements, then reorder or sharpen the relevant bullets rather than adding unsupported keywords. Change shared wording once. Put variant-specific phrasing in the target content layer and keep layout in the template. For LaTeX drivers and archiving details, read [Resume versioning](references/resume-versioning.md).
4. **Verify the output.** Build the requested artifact locally with the project's documented engine. Rebuild other active variants touched by shared changes. Check extracted text for omission, duplicate entries, stale facts, and broken links. If layout or wrapping changed, inspect every rendered page for clipping, overflow, orphaned headings, and readability. For a template-only refactor, compare before/after renders and investigate unexplained differences. State which checks could not run.
5. **Separate build from release.** A local PDF build is not a website deployment or an Overleaf sync. Upload, deploy, send, or replace a profile attachment only when the user separately authorizes the destination. If publishing is requested, verify the live artifact matches the new source. Report the changed files, rendered artifacts, and checks concisely.

Actual CVs, role drafts, archived bullets, and identifying metadata belong in the user's private workspace, not in this skill, committed examples, or shared logs.

# Resume versioning for shared LaTeX sources

Adapt the existing project rather than imposing a new layout. When setting up a shared layout, separate these layers:

| Layer | Owns |
|---|---|
| Private profile | Contact details and identity links |
| Content | Verified wording, with separate target overrides where needed |
| Template | Typography, spacing, and layout macros |
| Driver | Selects a profile, content variant, template, and build options |
| Private wording archive | Exact outgoing text, date, and why it was superseded or cut |

- A variant should be a composition, not a copied resume. Drivers should not contain display prose. Keep visual markup out of shared content; add or adjust a template macro instead of hand-tuning spacing in a bullet.
- Before substantial replacement, preserve the old wording verbatim in private version history or an ignored local archive. Mark wording removed only for space as a candidate, not as factually wrong. Avoid committing old wording if the user is asking to remove sensitive data.
- For a content change, compare old and new extracted text and page count. For a structural change, render all affected drivers before and after with the same engine/settings and investigate unexpected changes. Compare rendered text and appearance rather than raw PDF file hashes, which can differ due to metadata. Local and hosted LaTeX engines may differ; do not claim hosted parity without checking the hosted render.
- A one-line bullet is not inherently weak. Prefer a specific action and verified outcome over filler. Read the result on the rendered page before cutting or expanding.

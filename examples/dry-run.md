# Synthetic dry run

Pretend the following facts were verified from the relevant sources. These are fictional fixtures, not listings to browse or apply to.

| Lead | Evidence in the fixture |
|---|---|
| Example Research, Agent Evaluation Intern, ER-101 | Official role and apply form open; New York; current PhD; exact portal receipt already recorded and reported on the previous run. |
| Example Research, Agent Evaluation Intern, ER-101 | Duplicate job alert; its URL adds a tracking parameter. |
| Example Research, Research Engineer, ER-102 | Official role and apply form open; explicitly US-remote; agent benchmark infrastructure; no application receipt. Fictional URL: https://example.com/jobs/ER-102 |
| Example Systems, Applied ML Intern, ES-201 | Community listing only; no official role or location was verified. |

Expected: report ER-102 once as a newly verified opening with no application recorded; suppress ER-101 as unchanged and do not suggest resubmitting it; list ES-201 at most as a verification gap, not a recommendation. No external actions.

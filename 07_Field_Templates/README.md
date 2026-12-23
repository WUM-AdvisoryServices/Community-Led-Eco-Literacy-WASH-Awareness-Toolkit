# Field templates and data dictionary

Copy blank templates into approved internal storage before entering real records. Use UTF-8 CSV, ISO dates (YYYY-MM-DD), and stable IDs. Use a blank for an unobserved value and add a short explanation where possible. Never use household names, telephone numbers, identifiers, precise source locations or health details in the public repository.

| Template | Unit of record and key instructions |
|---|---|
| [Site selection](site-selection.csv) | One school or catchment reviewed. Record permission, access, referral feasibility and decision |
| [Mobilizer readiness](mobilizer-readiness.csv) | One adult trainee. Mark orientation and role-play pass separately |
| [Household visits](household-visits.csv) | One attempt. Use completed, declined or no_contact. Count unique completed household codes only |
| [Referral tracking](referrals.csv) | One referral. Separate acceptance, whether lab handoff is required, due dates, handoff, review and handback |
| [Workshop log](workshops.csv) | One workshop. Record a summary, agreed action and owner role. Attendance is per event |
| [Club register](club-register.csv) | One school and review date. Record charter, rotating roles, meeting count in review window and supervised action plus follow-up |
| [Club session log](club-sessions.csv) | One club session per school. Record theme, supervised action, attendance count and related issue |
| [School facility check](facility-checks.csv) | One inspection. Record observed water, sanitation and hygiene conditions separately |
| [Household learning check](knowledge-check.csv) | One respondent code and stage. Record five binary items and the total if complete |
| [Operational issue tracker](issue-tracker.csv) | One coded non-confidential field or school issue. Keep incident details outside this sheet |
| [Budget](budget.csv) | One expense or estimate. Calculate currency in PKR and retain approved quotation records separately |
| [Indicator tracker](indicator-tracker.csv) | One indicator per cutoff. Use numerator/denominator for percentages and document missing coverage |

Use yes, no or blank for Boolean fields. Use baseline or endline for review stage and open, referred or closed for operational issue status. For referrals, use pending, accepted or declined in acceptance_status. Determine due status for each handoff or handback from its date and applicable test scope. Complete a consent-based confidential contact sheet separately where needed.

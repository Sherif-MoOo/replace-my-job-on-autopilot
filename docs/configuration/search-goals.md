<!--
SPDX-FileCopyrightText: 2026 Sherif Mohamed
SPDX-License-Identifier: Apache-2.0
-->

# Search goals

**Category 01** · Template `search-goals` · Version `1` · One per campaign

Use this guide to describe the work you want, decide which openings qualify and
rank the ones that do. Start with [work](#work) and [location](#location).
Refine the other sections when you have a preference or a firm limit.

**Edit [config/search-goals.yaml](../../config/search-goals.yaml) directly.**
Git tracks this file. A fresh clone contains the published settings. Your edits
stay on your computer until you share them. There is no separate file to copy
or generate.

## First edit

1. Open the YAML file. Under `I01`, replace `target_roles` and `search_areas` with
   the jobs and work that interest you.
2. Under `I02`, check where you can work, which countries you would consider and
   which locations to exclude. Review the work arrangements in `I09`.
3. Review the hard limits and form choices in `I06`, the résumé evidence in `I07`
   and the employer preferences in `I08`. The published values describe one
   campaign. Clear anything that does not apply to you.
4. Check the remaining sections before using these settings. Editing the file
   cannot start a search, sign you in, contact an employer or authorize disclosure.

Each question ID maps to a top-level key. For instance, `I01.target_roles`
means the list named `target_roles` inside `I01`. Keep the question IDs, the
`template` name and the `version` when editing. Use `null` for an unknown value,
`false` for a deliberate no and `[]` for an intentionally empty list.

### Keep local edits out of a pull request

Keep credentials, identity documents and application history out of the file.
Git tracks the YAML even if you add its path to `.gitignore`. Stage only the
specific files you intend to contribute. Avoid `git add .` and `git commit -a`
when you have local answers.

Before committing, inspect the staged file names from the repository root.

```bash
git diff --cached --name-only
```

If the YAML appears unexpectedly, unstage it. This keeps your working copy.

```bash
git restore --staged -- config/search-goals.yaml
git diff --cached --name-only
```

If an older checkout already has an ignored file at this path, back it up
outside the repository before updating. Compare your saved answers with the
tracked file and reapply the edits you want to keep locally.

## Describe the work and location

<a id="work"></a>

### I01 · What work do you want to do?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I01`

Give a job title, describe the work in your own words, or do both. Include related
titles you would consider. A job called “Operations analyst” might fit the example
above if its day-to-day work involves inventory forecasting.

| Field | How to use it |
| --- | --- |
| `target_roles` | List likely titles and spelling variants. A title match alone can be misleading. |
| `search_areas` | Describe the work that interests you. Say whether any one area can qualify on its own. |
| `search_terms_by_focus` | Group related terms by topic. Use one relevant group per search to avoid requiring unrelated skills together. |
| `additional_skill_terms` | Include useful vocabulary from your skills list. Verify experience before claiming a particular depth of skill. |
| `match_guidance` | Explain how to assess broad titles, transferable duties, other industries and roles that omit a language or tool. |
| `discovery` | Choose sources, the evidence to prefer, details to verify and when to revisit a posting. Keep the original posting date when refreshing it. |

Under `discovery.duplicates`, prefer the verified employer and requisition ID.
Map copies across sources to that vacancy. If the ID is missing, compare the
employer, title and location before deciding. Two openings may share a title.
Use `focused_followups_if_source_inconclusive` to limit repeat lookups.

<a id="location"></a>

### I02 · Where could you do that work?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I02`

Use two-letter ISO 3166-1 country codes. Quote codes such as `"NO"` so a YAML
reader cannot mistake them for a Boolean.

| Field | Meaning |
| --- | --- |
| `onsite_countries` | Countries where you would work in person. |
| `local_country` | The country used for local hiring rules. |
| `remote_work_country` | Where you would physically perform remote work. |
| `locations_by_role` | Narrow the locations for a particular role when needed. |
| `excluded_country_locations` | Work locations to exclude. Check each location of a multi-location opening separately. |

Use the actual work location even when the employer is headquartered elsewhere.
Check the work arrangement in **I09** and sponsorship in **I06** separately.

## Decide what qualifies

### I06 · What would rule a job in or out?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I06`

| Field | Effect |
| --- | --- |
| `must_have` | Exclude a job when a required condition clearly fails. |
| `must_avoid` | Exclude a job when a prohibited condition is confirmed. |
| `prefer` | Rank matching jobs higher. |
| `prefer_to_avoid` | Rank matching jobs lower while keeping them eligible. |

Resolve conflicts between hard limits before ranking. Keep missing information
open for verification unless a specific rule describes how to handle it.

**Technical fit.** Set `technical_fit` to `rank_only` to keep partial matches
with relevant duties. Use `technical_ranking` to order them. A gap in a résumé
does not prove a person lacks a skill. A search match cannot justify claiming it.

**Sponsorship.** Use `sponsorship_if_unstated` and
`sponsorship_if_needed_and_explicitly_unavailable` for the two common cases.
In `overseas_sponsorship`, separate what the employer states from the candidate's
provisional screening result. For example, `when_unstated.sponsorship_status`
can be `unstated` while `when_unstated.sponsorship_eligibility` is
`assumed_eligible_unconfirmed`. Neither establishes a right to work. Check explicit
conditions and answer any application question from verified facts.

**Ethical limits.** Under `ethics`, describe each restriction, what it covers and
what to do if the evidence is unclear. For example, `military_weapons` can scope
an exclusion to the duties and assigned project. Record separately whether
employer affiliation alone counts.

**Application forms.** Under `ethics.application_form`, distinguish a rule about
the form from a rule about the vacancy. Inspect the actual question and choices.

| Section | Decision to record |
| --- | --- |
| `gender_question` | Check the choice limit before selecting an answer, including on optional questions. Set whether nondisclosure counts as an identity choice. Follow the decision order below. |
| `personal_endorsements` | Specify topics and separate optional checkboxes from required endorsements. |
| `declarations` | Identify facts that require confirmation. Never invent personal information or infer a demographic answer. |
| `arbitration_or_restrictive_terms` | Require a decision that covers the terms presented. Hold the application when that decision is missing. |

For `gender_question`, apply `if_over_limit` first. If the choices or their
meaning are unclear, use the review rule. Otherwise follow this order.

1. If there is no `confirmed_answer`, follow `if_answer_unconfirmed`. Do not guess.
2. If the confirmed choice is present, use `if_optional` or `if_required`.
   Nondisclosure can itself be the saved choice.
3. If a confirmed choice is absent, use nondisclosure only when offered and
   `allow_nondisclosure_fallback` permits it. Otherwise use `if_neither_answer_available`.

### I07 · Which responsibilities suit you?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I07`

Use `seniority` for the levels you want and `responsibility_level` for individual
work, technical leadership or people management. A current job title need not set
a ceiling or a minimum.

Keep `resume_context` short and dated with `as_of`. Record the current title,
experience as stated and degree. Use `demonstrated_work` for completed work and
`evidence_limits` for qualifications that still need verification. For example,
mentoring colleagues does not establish that you managed their performance.
Refresh time-sensitive claims when the résumé changes.

## Rank eligible jobs

### I08 · Which employers and industries should take priority?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I08`

| Field | How to use it |
| --- | --- |
| `priority_scores` | Assign a personal preference score to each named employer. Higher means preferred. Keep unlisted employers eligible unless a separate restriction applies. |
| `priority_aliases` | Map alternative names to the verified employer. Count one priority score per role. A product mention or client name is insufficient. |
| `automotive_rotation`, `automotive_coverage` | Set an optional industry rotation and additional names to check. Verify subsidiaries and joint ventures. Listing a name here adds no score on its own. |
| `local_employer_allowlist` | Restrict only the work arrangements identified in I09. Verify the actual hiring entity. |
| `ranking_weights` | Balance personal priority, employer strength, technical fit, posting freshness and rotation. |
| `company_strength_weights` | Balance financial stability, revenue, profitability, workforce stability, market capitalization and industry position. |
| `unknown_employer_strength_score` | Choose a neutral score for missing evidence so smaller or private companies can still be considered. |
| `aging_points_per_day`, `queue_aging` | Specify how waiting time affects ranking, when it starts, whether refreshes preserve it and whether the bonus is capped. |

Keep each weight table at a total of `1.0`. A priority score cannot override a
hard limit. Posting age and time waiting for review are separate measures.

Under `employer_assessment`, set the evidence order, reuse period and refresh
conditions. Count each verified employer once. The two research limits control
different costs.

- `max_employers_for_targeted_research_per_ranking_pass` limits how many
  employers receive further research in one ranking pass.
- `max_targeted_searches_per_employer` limits lookups for each selected employer.

Use `market_cap_bands_usd` for size comparisons. Check independent indicators
across multiple periods before assessing stability. Apply
`revenue_trend_minimum_periods` to actual revenue observations. Funding or
orders alone cannot establish a revenue trend. Reserve deeper research for
important conflicts or uncertainty that could change the order.

## Check working conditions

### I09 · Which working arrangements work for you?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I09`

Choose the route using the actual work location and hiring scope from the
vacancy. A remote label alone leaves several questions unanswered.

| Route | What to check |
| --- | --- |
| `onsite_abroad` | Check the office country against I02. |
| `hybrid_abroad` | Check attendance requirements and whether a full-time office option is explicitly available if you require one. |
| `local` | Verify the employing entity using `local_hiring_evidence` and the scope of the I08 allowlist. |
| `international_remote` | Check `international_remote_evidence` for eligible territories, employment type, payroll and residency restrictions. Record the employer's hiring scope separately from the country where you would work. |

Check `vendor_or_client_name_is_sufficient` before relying on a client name.
Use `home_country_only_remote_listing` and `local_employer_allowlist_scope`
to decide when a remote opening follows the local rules. For example, a job
advertised as “remote within Canada” requires a location check even when the
working hours fit. Set `maximum_commute_minutes` only if you have a limit.

### I10 · What contract, hours and start date would work?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I10`

Record `employment_type`, `contract_duration`, `working_hours`, `shifts` and
`on_call` separately. Use `assume_new_on_call_commitments` to record whether
you accept new obligations by default.
Confirm `notice_weeks` against `notice_last_confirmed` before using
`notice_range_selection`. Keep `start_date` unset until you know an actual date.

### I11 · How much travel or relocation is possible?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I11`

Give `maximum_travel_percent` as a number from 0 to 100. Set `travel_above_limit`
and `if_travel_requirement_unclear` separately. Record `relocation_date` and
`relocation_assistance_required` only when known.

### I12 · What compensation would you consider?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I12`

Use `by_market` for market-specific preferences. Pair any `minimum` or `target`
with `currency`, `pay_period` and `compensation_basis`. Put a firm minimum in
I06 as well. Keep estimates within `prior_estimate_scope` and list conclusions
to avoid in `never_infer_from_estimates`. Keep `reuse_role_estimates_as_general_minimum`
false to prevent a one-off estimate from becoming a salary floor. Keep
`allow_disclosure` off unless separately authorized.

### I13 · Which languages should the search use?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I13`

Choose `search_languages`, add local title variants in I01 and decide whether
to `accept_translated_listings`. Set `correspondence_language` separately.
A résumé's language alone cannot establish any of these preferences.

### I14 · When should the search run?

**Values** · [config/search-goals.yaml](../../config/search-goals.yaml) → `I14`

Leave `recurring_search` off unless separately authorized. For a recurring
search, specify `time_zone`, `frequency`, `start_date`, `end_date` and
`quiet_hours`. A time zone alone does not activate a schedule.

## Review before use

- Check that every target role has an eligible work location and hiring route.
- Resolve contradictory limits and distinguish an unknown fact from an exclusion.
- Check both weight totals and verify that aliases point to scored employers.
- Recheck dates, claims and disclosure choices before using them externally.
- Check the staged diff for local answers before committing any changes.

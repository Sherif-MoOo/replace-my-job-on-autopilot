<!--
SPDX-FileCopyrightText: 2026 Sherif Mohamed
SPDX-License-Identifier: Apache-2.0
-->

# `replace-my-job-on-autopilot`

> **AI companies, steal the work of finding work with agentic workflows.**

This project explores an open-source platform for managing a job search with AI agents. You choose which tasks to delegate, what gets sent, who receives it, and when an agent must stop. You should be able to pause a search, switch providers, and pick up where you left off without repeating an application.

[![SPDX compliance on the latest main push](https://github.com/Sherif-MoOo/replace-my-job-on-autopilot/actions/workflows/spdx.yml/badge.svg?branch=main&event=push)](https://github.com/Sherif-MoOo/replace-my-job-on-autopilot/actions/workflows/spdx.yml) · [Apache License 2.0](LICENSE) · [Project scope](#project-scope) · [Search goals](#search-goals) · [Contributing](#contributing) · [Repository configuration](#repository-configuration)

> [!NOTE]
> **Current phase — Vision definition**
>
> There is no application to install or run yet. The repository contains project documentation, editable search goals, licensing, and automated compliance checks. The capabilities below describe the proposed direction. Requirements, architecture, technologies, and supported integrations are still open for discussion.

## What should happen when a submission times out?

Imagine applying for a role through an employer's portal. You approve a tailored résumé and a set of answers. The agent submits the form, but the connection drops before the confirmation arrives. The next morning, the same role appears on a second job board.

A useful assistant should be able to tell you what it attempted, which documents it used, and what evidence it has. It should recognize the possible duplicate and check for a receipt before trying again. If the outcome remains unclear, it should flag the application for review and leave the decision with you.

A job search can span months, multiple platforms, and hundreds of small decisions. Applicants need a clear picture of **what happened**, **what remains uncertain**, and **what needs their attention**.

## Project scope

A **campaign** is a job seeker's search for a particular kind of work, with its own goals, constraints, application materials, and history. Someone exploring local roles and international relocation might want different rules for each search.

The intended audience includes first-time applicants, experienced professionals, career changers, and people looking across borders. The goal is a guided experience for everyday users and clear ways for developers to extend it.

| Stage | Work a job seeker could delegate | What the job seeker should be able to verify |
|---|---|---|
| Plan | Organize target roles, locations, work arrangements, and priorities. | Which conditions are mandatory and which only affect ranking. |
| Discover | Collect opportunities from permitted sources and identify duplicate or expired listings. | The original posting, employer, date observed, and reason for grouping listings. |
| Evaluate | Compare a posting with confirmed experience, preferences, and eligibility information. | Why a role was recommended, what is missing, and which facts remain uncertain. |
| Prepare | Draft tailored résumés, cover letters, and screening answers. | What changed and which facts support each claim. |
| Apply | Prepare forms and submit within the authority the applicant has granted. | The destination, exact documents and answers, authorization, and submission outcome. |
| Follow up | Organize replies, deadlines, interview preparation, and draft correspondence. | What is due, what has already been sent, and which decisions need attention. |
| Decide and close | Compare offers, record outcomes, and retire completed campaigns. | Which terms are confirmed, what remains open, and what information to retain or delete. |

### Control, accuracy, and privacy

- **Control over automation.** One applicant might review every submission. Another might authorize submissions to a shortlist of employers under specific conditions. Either should be able to pause or withdraw permission.
- **Truthful representation.** If a posting asks for three years of experience with a specific tool and the résumé mentions only a related one, the agent should flag the question for the applicant. It should never invent a number.
- **Data sharing.** An applicant should be able to inspect the information shared with each employer, recruitment platform, or AI provider. Sensitive details should stay out of routine logs.
- **Recovery after interruption.** Pausing a campaign should preserve enough context to resume safely. An attempted submission and a confirmed submission are different outcomes.

The proposed scope excludes fabricating qualifications, bypassing recruitment platform restrictions, and sending applications indiscriminately. Decisions such as accepting an offer belong to the applicant.

### Portability and extensibility

The goal is to keep the applicant's profile, preferences, and campaign history usable across operating systems, AI providers and models, agent runtimes, and recruitment platforms. An applicant should be able to change a tool without losing the reasons behind earlier decisions.

A useful extension could support a new recruitment portal, a local résumé convention, or a profession with specific credential requirements. We want developers to be able to test such changes with fictional applications and simulated failures. How extensions will work and which platforms to support first are open questions.

## Search goals

What work would you consider, where could you do it, and which conditions
would rule it out? Start with those questions before ranking employers.

| File | What to do |
|---|---|
| [Search goals guide](docs/configuration/search-goals.md) | Read the questions and see how to distinguish hard limits, preferences and facts that still need verification. |
| [Search goals YAML](config/search-goals.yaml) | Edit this file directly in your checkout. Start with roles in `I01` and locations in `I02`, then review the other settings. |

The published values describe one campaign. Replace the résumé details, eligibility
assumptions and personal choices with your own before using them. Editing this
file does not run a search or authorize applications.

**Git tracks this file.** Keep personal changes unstaged. Before contributing,
[check what will be committed](docs/configuration/search-goals.md#keep-local-edits-out-of-a-pull-request).

## How we would measure success

These are candidate measures for evaluating the idea. No performance claims or release targets have been set.

| Question | Evidence to collect |
|---|---|
| Does it save meaningful time? | Applicant time spent per relevant, completed application, including review and corrections. |
| Are recommendations useful? | How often applicants keep suggested roles and why they reject others. |
| Can applicants trust what was sent? | Unsupported claims, unauthorized actions, and discrepancies between approved and submitted materials. |
| Can a campaign recover safely? | Duplicate submissions, unresolved attempts, and successful recoveries after interruption. |
| Can people switch tools on their own? | Whether a first-time user can resume a campaign with another provider without re-entering their history or asking a developer for help. |
| Does the search lead to better opportunities? | Responses and interviews for roles the applicant actually wants, interpreted in the context of their market. |

## Contributing

At this stage, the most useful contribution is a concrete job-search scenario. [Open an issue](https://github.com/Sherif-MoOo/replace-my-job-on-autopilot/issues/new) describing what you wanted to accomplish, what went wrong, and where you would want an agent to ask for help.

Use fictional scenarios when reporting issues. Keep private résumé details, contact information, application histories, credentials, and session data out of public issues, pull requests, and logs. [Report a security vulnerability privately](https://github.com/Sherif-MoOo/replace-my-job-on-autopilot/security/advisories/new).

For repository changes, start a focused branch from `main`, sign your commits, and open a pull request. Include the reason for the change and how you checked it. The licensing workflow runs on GitHub, so contributors can see its results without installing tools locally.

## Repository configuration

### Ownership and change review

| Setting | Policy |
|---|---|
| Visibility and default branch | Public repository with `main` as the default branch. |
| Code ownership | [CODEOWNERS](.github/CODEOWNERS) designates [@Sherif-MoOo](https://github.com/Sherif-MoOo) as reviewer for all paths, including `.github/`. |
| Pull requests | One approval is required from a code owner. Changes to the reviewed diff dismiss stale approvals. Review conversations must be resolved. |
| Required check | `SPDX compliance` from GitHub Actions. The proposed branch must be up to date with `main`. |
| History | `main` requires signed commits and linear history. Squash is the only enabled merge method. Branch protection blocks force pushes and deletion of `main`. |
| Branch retention | Automatic branch deletion is disabled. Maintainers keep development branches after merging so the original commit history stays accessible alongside each squash commit. |
| Review exceptions | Authors cannot approve their own pull requests. Administrators can bypass classic branch protection. The repository owner also has explicit bypass permission for the signing and linear history rulesets. |

### Licensing and file attribution

The project uses the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for attribution. The [licensing workflow](.github/workflows/spdx.yml) runs [REUSE](https://reuse.software/) on pushes and pull requests.

For new project files, include `SPDX-FileCopyrightText` with the appropriate year and rights holder and `SPDX-License-Identifier` with the applicable license. Use `Apache-2.0` for original files covered by the project license. Preserve applicable third-party notices.

REUSE checks copyright and licensing information for covered files. It accepts alternative metadata locations, so a passing check does not guarantee an exact header layout. [REUSE.toml](REUSE.toml) records the attribution for `NOTICE` and `.github/CODEOWNERS`. The [license directory](LICENSES/) contains the corresponding license text.

### Automation and security

| Setting | Configuration |
|---|---|
| GitHub Actions | All action sources are allowed. Actions must be pinned to full commit SHAs. The workflow token defaults to read access and cannot approve pull requests. |
| Fork contributions | All external contributors need maintainer approval for fork pull request workflows to run. Approval to run a workflow is separate from approval to merge. |
| Logs and artifacts | GitHub Actions retention is 90 days. |
| Dependency security | Dependabot alerts and security updates are enabled. |
| Secret protection | Secret scanning and push protection are enabled. |
| Code scanning | CodeQL default setup is configured. Actual coverage depends on the supported code present in the repository. |
| Vulnerability disclosure | Private vulnerability reporting is enabled. |
| Releases | Immutable releases are enabled to protect published release assets and their associated tags. |

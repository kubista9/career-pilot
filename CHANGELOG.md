# Changelog

All notable changes are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.0] - 2026-12-01

### Added

- The `career-pilot` skill with three modes: `run`, `sync` and `review`.
- Helper commands: `doctor`, `setup-check`, `tracker`, `score`, `letter-check`, `brief` and `privacy-check`.
- A fake example profile, CV and seed files for new users.
- A private-data guard in CI: file and value checks plus a gitleaks secret scan.
- Docs: getting started, profile, scoring, privacy, skill conventions and the workflow diagram.
- Plan-first letters, two approval steps, follow-up emails and dry runs in the modes.
- Follow-up emails: find rejected and stale jobs and record sent follow-ups.
- Search stages with radius, maximum age and one subagent per board.
- A check on every run for whether an application needs a CV.
- Next-step suggestions for every job in the run summary.
- Letter drafts go through the user's own writing-style skill.
- ATS research with sources and a list of local checks.
- The target workflow doc with diagrams and a table per step.
- Preflight, knock-outs and the sent steps in the workflow diagram.
- Application forms are filled in during prepare and never submitted.
- Optional `form_facts` and `accounts` blocks in the profile.
- `tracker update` changes the fields of one job and logs a sent job in one step.
- Dependabot for the GitHub Actions, issue and pull request templates, `CONTRIBUTING.md` and `SECURITY.md`.
- A Ko-fi link in `.github/FUNDING.yml`.

### Changed

- `letter-check` measures the letter body only and accepts limit overrides.
- The private-data workflow runs gitleaks directly.
- `privacy-check` finds national-format phone numbers and reports a file over 1 MB instead of skipping it.
- A broken profile is reported by line number and `privacy-check` goes on with the content scan.
- CI actions bumped: `actions/checkout` to 7 and `astral-sh/setup-uv` to 7.

### Fixed

- Tracker: duplicate detection, hand-added columns are kept and writes are guarded.
- Tracker: `followups --days` keeps the profile defaults and a job is no longer listed after two status requests.
- Tracker: an empty tracker keeps hand-added columns and one-word titles give no `similar:` warning.
- `brief` gives the sync slice its `sources`.
- `letter-check` finds the greeting and sign-off by position and shape and reads bad input safely.
- `doctor` resolves relative source paths inside the data dir.

[Unreleased]: https://github.com/kubista9/career-pilot/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/kubista9/career-pilot/releases/tag/v0.1.0

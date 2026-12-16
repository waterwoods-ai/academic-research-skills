# Upstream

This repository began as a fork of Cheng-I Wu's Academic Research Skills (ARS) (https://github.com/Imbad0202/academic-research-skills, CC-BY-NC 4.0).
Since 2026-10-06 it is maintained as its own product (Tom's decision): the
security track is part of the suite, any file may be edited, and upstream is
a reference to learn from, not a source to merge.

- **Last reviewed upstream commit: 58c9e98** (ARS v3.24.6 plus 14 later changes on upstream `main`, reviewed 2026-12-16)
- Upstream remote: `upstream` → https://github.com/Imbad0202/academic-research-skills.git
- `main` stays frozen at the last merged upstream commit as a comparison
  baseline; all work is on `dev`.

## Reviewing an upstream update

1. Run `git upstream-review` on `dev`. It fetches upstream and lists the
   commits and changed files since the last reviewed commit. Nothing is merged.
2. Read the upstream changelog for those commits. Decide each change:
   **PORT** (take as is), **ADAPT** (take, changed for this suite) or **SKIP**
   (with the reason).
3. Port on `dev` by hand, or with `git cherry-pick -x <id>` /
   `git diff <old> <new> -- <path> | git apply`. Then run the checks
   (`bash security-track/tests/run_all_checks.sh` and `bash security-track/tests/compare_upstream_lints.sh`).
4. Add a row to the review log below and move "Last reviewed upstream commit"
   to the newest upstream change you reviewed.

## License

Upstream is CC-BY-NC 4.0. Keep its attribution (LICENSE, NOTICE, citation
file, author credits) and keep the work non-commercial.

## Review log

| Date | Upstream range | Outcome |
|---|---|---|
| 2026-09-30 | v3.19.0 → v3.22.2 (`af2797c..333fd5e`) | Merged in full: the last merge before the 2026-10-06 policy change |
| 2026-10-06 | v3.22.2 → v3.23.0 (`333fd5e..6ab4b03`, 16 changes) | **PORT all 16** with `git cherry-pick -x` (Tom: take them all, including the new skill). 13 pipeline, schema, ledger and registry fixes; `sr-screener` (#919) and its CSV-formula fix (#951); the v3.23.0 release notes. **ADAPT** where our files differ: skill and mode counts are 10 skills / 35 modes; `sr-screener` is registered beside our five skills; the routing core keeps both upstream's Screening boundary paragraph and our Security-first default (11 copies); the `academic-pipeline/SKILL.md` content lock is re-pinned for our routing paragraph (all other locks equal upstream's). Pre-port state: branch `backup/pre-port-3.23.0`. |
| 2026-12-09 | v3.23.0 → v3.24.5 and 26 later changes on `main` (`6ab4b03..d03c5ed`, 134 changes) | **PORT all 134** with `git cherry-pick -x` (Tom: proceed). Two picks needed a resolution; both took upstream's lines and were adapted afterwards: the `academic-pipeline/SKILL.md` content lock (#961) and the version and skill-count lines of the two plugin manifests (v3.23.1 release). **ADAPT**: our six skills are listed in `plugin.json` `skills[]` and the `skills/` symlinks are removed, as upstream did for its five (#1035); the manifests say 11 skills; our six `SKILL.md` files carry the new routing-core block (12 copies, our Security-first default kept); the pipeline content lock is re-pinned for our routing paragraph; `compare_upstream_lints.sh` passes when an expected difference does not occur (the baseline is not on a release tag, so `check_changelog_covers_merges` fails on both trees). Pre-port state: branch `backup/pre-port-3.24.5`. |
| 2026-12-16 | v3.24.5 and 26 later changes → v3.24.6 and 14 later changes on `main` (`d03c5ed..58c9e98`, 27 changes) | **PORT all 27** with `git cherry-pick -x` (Tom: merge if possible). One pick needed a resolution, the v3.24.6 release commit, on the same lines as last time (the version and skill-count lines of the two plugin manifests, the `academic-pipeline/SKILL.md` content lock); upstream's lines were taken and adapted afterwards. **ADAPT**: the manifests say 11 skills; the new routing-core line (#1260: a short manuscript edit routes to `academic-paper` revision mode) is added to our six `SKILL.md` files; the pipeline content lock is re-pinned for our routing paragraph. Note: the citation check now reads a numbered list as IEEE only in first-appearance order (#1239, #1240); ACM and USENIX lists are sorted by author, so those papers need the venue's style named (`big4_venue_profiles.md` gives it). Pre-port state: branch `backup/pre-port-3.24.6`. |

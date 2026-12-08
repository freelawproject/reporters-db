# Version History

## Future Versions

 - All dates are dialed in to the nearest year for every edition of
   every reporter (some still require research beyond what Blue Book
   provides). See `issue #7 <https://github.com/freelawproject/reporters-db/issues/7>`__
 - All dates are dialed into the correct day for every edition of
   every reporter.
 - International Reporters added?
 - Other features (suggestions welcome)?

## Upcoming Changes

 - Add 18 Pennsylvania reporters found while auditing CourtListener's coverage (17 county reporters and the statewide Municipal Law Reporter): Dauph., Erie Co. L.J., Westmoreland L.J., Berks Co. L.J., Bucks Co. L. Rep., Leh. L.J., Schuyl. Leg. Rec., Fay. L.J., Cumb. L.J., Beaver Co. L.J., Mun. L. Rep., Lyc. Rep., Leb. Co. L.J., Cambria Co., Northampton Co. Rep., Monroe L.R., Adams L.J. and Lawrence L.J. Start dates are not yet researched.
 - Add the no-period variations found in the same audit to 11 Pennsylvania reporters already listed: "PLJ" (Pitts L.J.), "Montg", "DelCo", "Fiduciary" (Pa. Fid.), "LuzLReg" (Luz. L.R.), "LackJur", "LancRev", "Chest", "NorthumbLJ", "WashCo" and "Som".


## Current Version
- 3.2.70 (2026-12-07)

Changes:

 - Add the all-caps "AM. TRIBAL LAW" variation of West's American Tribal Law Reporter ("Am. Tribal Law"), as written by the scan portal (#301)

## Past Versions

- 3.2.69 (2026-11-30)

Changes:

 - Add all-caps, no-period series variations to the West regional reporters: "NW3D" (N.W.3d), "NE2D" and "NE3D" (N.E.), "SE2D" (S.E.), "P2D" and "P3D" (P.), and "A2D" and "A3D" (A.). Also add the "A3d" variation of A.3d. (#297)

- 3.2.68 (2026-11-18)

Changes:

 - Drop support for Python 3.9 and 3.10, which are EOL (3.9 is no longer available on GitHub's ubuntu-latest runners), and add support for Python 3.14 (#289)
 - Publish to PyPI with trusted publishing instead of an API token. (#291)
 - Add the "FLRA" variation of Decisions of the Federal Labor Relations Authority, and start that edition in 1979, the year the Authority began issuing decisions. (#293)

- 3.2.67 (2026-10-09)

Changes:

 - Add a PR template with an AI Disclosure section (#276)
 - Add "N.M.I." and "N. M. I." variations to Northern Mariana Islands Reporter ("N. Mar. I.") (#283)

- 3.2.66 (2026-06-25)

Changes:

 - Add "I&N Dec" variation and example to I. & N. Dec. reporter (#257)
 - Add no-trailing-period "App. Div. 2d"/"App. Div. 3d" variations to A.D. reporter (#258)
 - Add "Cal.3rd" and "Cal.2nd" variations to California Reports ("Cal. 3d", "Cal. 2d") (#262)
 - Add unspaced "USPQ2d (BNA)" and bracketed "[BNA]" variations to U.S.P.Q. (BNA) reporter (#248)

- 3.2.65 (2026-05-19)

Changes:

 - Add Virgin Islands Superior Court neutral citation reporter (VI Super) (#252)

- 3.2.64 (2026-03-25)

Changes:

 - Add Wash. 3d reporter
 - Add Wash App 2d
 - Add Arizona Digest
 - Add variations
 - Update United States Patents Quarterly with a pattern observed in USPTO and the reporter's own usage

- 3.2.62 (2025-11-21)

Changes:

  - Add Wash. 3d reporter

- 3.2.61 (2025-10-20)

Changes:

 - Add NW3d series


- 3.2.59 (2025-10-08)

Changes:

 - Add regex and examples to DNH #235


- 3.2.58 (2025-08-27)

Changes:

 - add Texas business court reporter #231

- 3.2.57 (2025-07-27)

Changes:

 - Remove repeated reporter `C.I.T.` and add it as a variation of `Ct. Int'l Trade`
 - Move variation `M.` to correct reporter `Mich.`
 - Update Volume regex

- 3.2.56 (2025-05-23)

Changes:

 - Add variation to Montana Neutral Citation
 - Standardize nominative reporters regex group names
 - Drop `six` dependency
 - Support Python 3.13
 - Add "P3d" abbreviation to reporters.json #224


- 3.2.54 (2025-02-21)

Changes:

- Add workflow to check for new entries in CHANGES.md file
- Update S.Ct. Regexes
- Add Changes to NY variations

 - 3.2.53 (2025-02-20): Add page variations for NY Slip Op and NY Misc 3d

 - 3.2.52 (2025-02-18): Add handful of variations found in NY

 - 3.2.51 (2025-02-05): Update A2d A3d

 - 3.2.50 (2025-02-04): Update NY2d and NY3d

 - 3.2.49 (2025-01-24): Update pypi github action workflow

 - 3.2.48 (2025-01-10): Update reporter.json and regexes.json

 - 3.2.47 (2025-01-10): Update reporter.json

 - 3.2.46 (2024-12-04): Update reporter.json

 - 3.2.45 (2024-11-13): Update reporters and regexes for many reporters

 - 3.2.44 (2024-08-23): Add NH Neutral Citation

 - 3.2.43 (2024-07-16): Add variations for a handful of reporters

 - 3.2.42 (2024-04-05): Update variations for US Code

 - 3.2.41 (2024-02-09): Add VI variation to V.I. (Virgin Islands)

 - 3.2.40 (2024-01-26): Update Nevada Advance Opinion variations

 - 3.2.39 (2024-01-25): Add Cal AG reporter

 - 3.2.38 (2024-01-04): Update NY Reporters

 - 3.2.37 (2022-01-11): Added many mlz_jurisdictions

 - 3.2.36 (2022-01-11): Cleanup Maine citations

 - 3.2.35 (2022-12-12): Add more reporters and variations

 - 3.2.34 (2022-11-11): Update to readme file

 - 3.2.33 (2022-11-11): Updates

 - 3.2.32 (2022-10-14): Fix Scotus regex variation

 - 3.2.30 (2022-09-13): Add more reporters and variations

 - 3.2.29 (2022-09-09): Add more reporters and variations

 - 3.2.28 (2022-09-07): Drop variation from pacific reporter

 - 3.2.27 (2022-09-05): Updates to reporters/variants and section

 - 3.2.26 (2022-07-20): Minor tweak to NW2d

 - 3.2.25 (2022-07-05): Bulk update continued, Update Fed. Reg. to laws.json

 - 3.2.23 (2022-06-29): Bulk update of reporters for import

 - 3.2.21 (2022-06-24): Update PA Reporters

 - 3.2.19 (2022-06-23): Update PA Reporters

 - 3.2.17 (2022-02-07): Update NY Reports.

 - 3.2.16 (2022-02-07): Historical NY reporters (2) added.

 - 3.2.15 (2022-02-02): Update regexes for a handful of old NY reporters.

 - 3.2.14 (2022-01-14): Add Kelly Reporter (GA), Update variations for I & N Dec. and update Oregon variations for historical citations.

 - 3.2.13 (2022-01-11): Add Cal Super Ct Reporter.

 - 3.2.12 (2022-01-11): Add various additional NY reporters from 1800s

 - 3.2.11 (2022-01-10): Add California and New York Reporters with various updates.  Including Coffey, Myrick and Cal. Dist. Ct.

 - 3.2.10 (2022-01-07): Update Arkansas regex to remove potential overlap between editions.

 - 3.2.9 (2022-01-06): Update Arkansas / Appellate Reports. Include regex patterns.

 - 3.2.8 (2022-01-05): Fix Arkansas Appellate Reports.  Divide into two editions. Book edition and neutral online edition.

 - 3.2.7 (2022-01-05): Fix Arkansas Reports.  Divide into two editions. Book edition and neutral online edition.

 - 3.2.2 (2021-06-30): Add F.4th and increment the doomsday clock one notch.

 - 3.2.1 (2021-06-04): Fixes bug with format of journals and adds json schemas to prevent regressions

 - 3.2.0 (2021-05-26): Adds federal administrative and executive materials. Adds U.S.C. to laws parsers.

 - 3.1.x: In addition to several regex enhancements, this version brings two new data files. The first file, `laws.json` provides regular expressions for parsing various state laws. The second, `journals.json` does the same for various law journals.

 Similar our existing data files, these two data files can be imported with `from reporters_db import LAWS, JOURNALS`.

 - 3.0.1: Various improvements to regular expressions

 - 3.0.0: New approach to regexes matches for non-standard reporters (see: `PR #38 <https://github.com/freelawproject/reporters-db/pull/38>`_). Notably, the ``cite_format`` and ``regexes`` fields have been removed from the root reporter object and have been replaced by ``regexes`` and ``examples`` nodes under the ``editions`` key. This allows us to create more granular per-edition examples and regexes.

    We are unaware of any usage of the old keys and they were a beta-quality feature, so we are removing them and moving forward. Get in touch if our assumptions here are wrong.

 - 2.0.7: Merges in main reporters from Harvard's LIL. Migrates to Github Actions from Travis.

 - 2.0.0: Adds 273 additional reporters, 443 new variations, and 301 new editions

 - 1.0.20: Adds tax courts

 - 1.0.13: Updates the case name abbreviations

 - 1.0.9: Updates the mlz\_jurisdiction field to be state-specific, per
   issue #1.

 - 1.0.2

   1. Adds tests to verify the data (see ./tests.py)
   2. Fixes a few data issues after applying tests

 - 1.0.1

   1. Bug fix after application to Lawbox bulk data
   2. Updates cite\_type for better granularity and to eliminate a few
      errors.
   3. Adds WL, LEXIS and U.S. App. LEXIS as specialty\_lexis and
      specialty\_west cite\_types.
   4. ``fed`` cite\_type has been converted to ``federal``

 - 1.0: Has all common Blue Book reporters, with their variations from
   the Cardiff database.

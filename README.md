# exiobase-bugs-public

**Front door for bug reports against the EXIOBASE data products.**

Found a wrong number, missing region, or unexpected value in a released
EXIOBASE dataset? Report it here or by email. We triage every report and
route it to the right build step.

## How to report

**Preferred: email [exiobase-support@googlegroups.com](mailto:exiobase-support@googlegroups.com).**
Email reports feed straight into our triage workflow and can carry
confidential context (who you are, what you are building, attached
spreadsheets) that you may not want on a public tracker.

Alternatively, [open an issue](../../issues/new/choose) in this repository
using the bug-report form. Anything you post here is public.

## When to report here

- You found a wrong number, missing region, or unexpected NaN in a
  released EXIOBASE dataset and don't know which build step produced it.
- You're a downstream user (footprint analyst, researcher, tool builder)
  and don't track which sub-repo owns which extension.
- Documentation contradicts the data and you want one of them fixed.

## When NOT to report here

- You already know which public repo is at fault. **File directly in that
  repo.** See the [org landing page](https://github.com/EXIOBASE) for the
  map of public repositories.
- It's a feature request for new methodology. Email us, or open it on the
  relevant public code repo so the discussion sits next to the code.

## What happens after you report

1. A maintainer triages within roughly a week.
2. The report is routed to the internal tracker or the owning code
   repository. Public issues get a note in the thread when the fix lands
   in a release.
3. Confirmed data issues are added to the known-issues list below.

## What to include

- **Dataset and year**: e.g. "EXIOBASE 3.11, year 2020, pxp MRIOT".
- **What you observed**: the file, sheet/cell, or array index, and the
  value. Paste a snippet, not a screenshot, where possible.
- **What you expected**: the correct value or a citation for what it
  should be.
- **How you read the data**: pymrio, raw CSV, our analysis tool, etc.

## Known issues by release

A curated list of confirmed, public-facing data issues, organised by
EXIOBASE version, will be maintained here (which releases are affected,
workarounds, and the release that fixes each one). Not yet populated.

## See also

- [EXIOBASE on Zenodo](https://zenodo.org/communities/exiobase) - DOI-stamped releases.
- [exiobase.eu](https://www.exiobase.eu) - public-facing site.
- [Org landing page](https://github.com/EXIOBASE) - what lives where.

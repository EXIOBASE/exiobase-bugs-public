# exiobase-bugs-public

**Front door for bug reports against the EXIOBASE data products.**

Found a wrong number, missing or unexpected value in a released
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

- You found a wrong number, missing values, or unexpected NaN in a
  released EXIOBASE dataset and don't know which build step produced it.
- You're a downstream user (footprint analyst, researcher, tool builder)
  and don't track which sub-repo owns which extension.
- Documentation contradicts the data and you want one of them fixed.


## What to include

- **Dataset and year**: e.g. "EXIOBASE 3.11, year 2020, pxp MRIOT".
- **What you observed**: the file, sheet/cell, or array index, and the
  value. Paste a snippet, not a screenshot, where possible.
- **What you expected**: the correct value or a citation for what it
  should be.
- **How you read the data**: pymrio, raw CSV, our analysis tool, etc.

## Known issues by release

**[KNOWN_ISSUES.md](KNOWN_ISSUES.md)**: confirmed data issues in the
EXIOBASE releases published on Zenodo, by version, with workarounds where
they exist.

## See also

- [EXIOBASE on Zenodo](https://zenodo.org/communities/exiobase) - DOI-stamped releases.
- [exiobase.eu](https://www.exiobase.eu) - public-facing site.
- [Org landing page](https://github.com/EXIOBASE) - what lives where.

## Licence

Everything in this repository is licensed under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE).

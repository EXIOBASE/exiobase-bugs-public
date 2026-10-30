# Known issues by release

Confirmed data issues in EXIOBASE releases published on Zenodo. Report new issues through the [front door](README.md#how-to-report).

---

## EXIOBASE 3.11.2

### Monetary tables

- **Electricity output in 2023-2024 is weakly anchored.** Tail-year
  electricity output is not well tied to observed data, and some countries move
  sharply. Recommend to use 2022 as the last year if doing electricity-sector specific analysis.
- **Basic plastics are over-allocated to the health sector** in the use
  tables of Spain, Portugal and Belgium (2021-2024), which inflates
  plastics-related health footprints in those countries.
- **Very small outputs give extreme intensities.** Screen intensities by
  output before ranking products.

### Extensions

Recommend to use 2023 as end-date for most analysis, as per below:
- **Fuel-combustion air pollutants other than CO2, N2O and NOx break series
  between 2023 and 2024** (for example SO2, particulates and heavy
  metals). Do not read 2023-2024 changes in these stressors as real.
- **Land is not available for 2024; deforestation covers 2001-2023.**
- **Employment for Rest-of-World Europe drops from 2022**, because source
  data for Ukraine is missing from that year.
- **Sulphur oxides are split across labels:** combustion is reported as
  `SO2`, process emissions as `SOx`. Sum both for total sulphur oxides.


---

## EXIOBASE 3.10.1 and 3.10.2

- **Fuel-combustion air emissions are zero for 2023 and 2024** (all
  stressor rows, ixi and pxp). Reported in
  [issue #1](https://github.com/EXIOBASE/exiobase-bugs-public/issues/1).
  Fixed in 3.11.2, which covers these years.
- **Combustion CO2 spike on cereal grains nec (US, RU).** Fixed in 3.11.2
  (US 2022: 228.9 Mt in 3.10.2, 24.5 Mt in 3.11.2).

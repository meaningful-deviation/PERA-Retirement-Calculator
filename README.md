# New Mexico PERA Pension Calculator

An independent planning prototype for estimating a New Mexico PERA gross pension under normal retirement, payment Option A. It is not affiliated with or endorsed by PERA.

**This document describes the calculator's current implementation, not an official determination of pension benefits or eligibility.** Browser checks verify that the implemented calculations behave as expected; they do not establish that every rule matches current law or every member's circumstances. Confirm your coverage, credited service, eligibility, and actual benefit with PERA before making retirement decisions.

## Use the Calculator

Open [the calculator](./pera-calculator.html) in a browser. The HTML file contains all application code and styles; it can also be downloaded and opened locally without installation or a server.

For GitHub Pages, the repository's `index.html` opens `pera-calculator.html`. There is one maintained copy of the calculator. `.nojekyll` tells Pages to serve the files as a static site.

## Inputs and Defaults

| Input | Default | Meaning |
| --- | --- | --- |
| Coverage Plan | State General Plan 3 | Select the plan that covers your employer and position. |
| Membership Tier | Tier 2 | Generally based on PERA membership history, not the start date of the current job. |
| Annualized Final Average Salary | $32,136.00 | An annual salary average entered by the user, not an automatically calculated average of a salary history. |
| Work Start Date | January 1, 2020 | The beginning of the continuous work period being modeled. |
| Date of Birth | January 1, 1980 | Used to estimate age and eligibility dates. |
| Service Credit | 5 years | Credit from the continuous work period being modeled. |
| Additional Service Credit | Off; 0 years | Optional prior or purchased credit not already counted in the main service field. |

Reset to Example restores these values.

### Coverage Plan and Tier

Coverage generally depends on the participating employer and covered position. The calculator does not identify a plan from an agency name. Users should check their PERA coverage information or ask payroll/HR for their coverage plan and membership tier.

The tier guidance generally distinguishes membership beginning before July 1, 2013 (Tier 1) from membership beginning on or after that date (Tier 2). Contribution refunds, withdrawal, and reentry history can affect the determination; confirm those cases with PERA.

The interface requests the annualized average of the highest 36 consecutive months of credited salary for Tier 1 and 60 consecutive months for Tier 2. It does not calculate that average or apply salary-history restrictions itself.

### Service Credit and Elapsed Time

The main Service Credit field serves two purposes: it contributes to the benefit calculation and sets the length of the continuous work period from the Work Start Date.

Additional Service Credit contributes to total credit but **does not add elapsed calendar time**. For a person returning after a break, use the return date as Work Start Date, enter the service for that work period in the main field, and enter eligible earlier credit separately. Do not count the same credit twice.

The calculator assumes additional credit qualifies for both benefits and eligibility. It does not distinguish purchased-credit categories, restored service, or credit that may count for only some purposes. PERA must confirm whether that assumption applies.

Each service field accepts 0–60 years in hundredths of a year. The slider moves in whole years. The +/− buttons and up/down keys change a service field by exactly one year while preserving any fractional amount, and are limited by the field's bounds. Disabling the optional section excludes its value from calculations.

## Benefit Calculation

Let:

- `S` = annualized final average salary.
- `Y` = main service credit + enabled additional service credit, rounded to two decimal places.
- `F` = the selected plan and tier's annual benefit factor, expressed as a percentage.
- `C` = the selected plan's maximum salary-replacement percentage.

For `Y < 5`, the calculator displays a zero pension and no eligibility date. Otherwise:

```text
Salary replacement (%) = min(Y × F, C)
Annual gross pension    = S × salary replacement / 100
Monthly gross pension   = annual gross pension / 12
```

The gross pension is the estimated amount at eligibility. It does not imply that payment begins when the modeled work period ends. Currency is displayed to two decimal places; salary replacement is displayed to two decimal places.

### Factors Encoded in the Current Version

These values document the code and require independent review against applicable PERA provisions. A dash means the plan is not offered for that tier in this calculator.

| Plan | Tier 1 Factor | Tier 2 Factor | Replacement Cap |
| --- | ---: | ---: | ---: |
| State General Plan 3 | 3% | 2.5% | 100% |
| State General Plan 2 (legacy) | 2.5% | — | 75% |
| State Public Safety Plan 1 | 3% | 3% | 100% |
| State Peace Officer | 3% | 3% | 100% |
| Juvenile Corrections Plan 1 (legacy) | 2.5% | — | 100% |
| Juvenile Corrections Plan 2 | 3% | 3% | 100% |
| Municipal General Plan 1 | 2% | 2% | 100% |
| Municipal General Plan 2 | 2.5% | 2% | 100% |
| Municipal General Plans 3–4 | 3% | 2.5% | 100% |
| Municipal Police / Fire Plan 1 | 2% | 2% | 100% |
| Municipal Police / Fire Plan 2 | 2.5% | 2% | 100% |
| Municipal Police / Fire Plan 3 | 2.5% | 2% | 100% |
| Municipal Police / Fire Plan 4 | 3% | 2.5% | 100% |
| Municipal Police / Fire Plan 5 | 3.5% | 3% | 100% |
| Municipal Detention Officer Plan 1 | 3% | 3% | 100% |

## Pension Eligibility Date

The date answers: **When could I begin collecting after completing the amount of work I entered?** It assumes the member stops working at the end of that period and earns no additional credit while waiting.

1. Project the work end date from Work Start Date plus the main Service Credit years.
2. Calculate total credit, including enabled additional credit.
3. Apply the selected plan/tier's modeled age and service requirements to that fixed total credit.
4. Show the later of the work end date and the date the age requirement is satisfied.

The result is an estimate of meeting age/service requirements, not a guaranteed payment commencement date. The model does not apply application deadlines, separation requirements, or first-of-month benefit commencement rules. It also does not move a historical result forward to today's date.

### Eligibility Rules Encoded in the Current Version

All modeled routes require at least five years of total credit.

| Tier / Plan Group | Modeled Eligibility |
| --- | --- |
| Tier 2 general plans | Age 65, or age plus total credit at least 85. |
| Tier 2 other supported plans | Age 60, or at least 25 years of total credit at any age. |
| Tier 1 general and other supported plans, except the exceptions below | 25 years at any age; or age 60 with 20 years, 61 with 17, 62 with 14, 63 with 11, 64 with 8, or 65 with 5. |
| Tier 1 Municipal Police / Fire Plans 3–5 | 20 years at any age; or age 61 with 17 years, 62 with 14, 63 with 11, 64 with 8, or 65 with 5. |
| Tier 1 State General Plan 2 and Juvenile Corrections Plans 1–2 | No calculated eligibility date; the interface directs the user to PERA for confirmation. Benefit amounts are still estimated. |

Tier 1 State Public Safety and Municipal Detention selections also display a reminder that special service-credit enhancements may apply. The code does not automatically calculate those enhancements.

### Date Arithmetic

Dates are evaluated and formatted in UTC to avoid differences caused by local time zones. Whole years use calendar anniversaries; fractional years use the proportion of time between successive anniversaries. An eligibility timestamp is rounded up to the next whole calendar date so it is not displayed before the modeled threshold is reached. JavaScript calendar behavior treats a February 29 anniversary in a non-leap year as March 1. These are modeling conventions, not verified PERA service-credit or birthday conventions.

### Examples

All examples below use Tier 2 State General Plan 3, a January 1, 1980 birth date, and a January 1, 2020 Work Start Date.

| Main Credit | Additional Credit | Work Ends | Pension Eligibility Date | Explanation |
| ---: | ---: | --- | --- | --- |
| 5 years | 0 | Jan 1, 2025 | Jan 1, 2045 | Work ends at age 45; with five years held constant, eligibility is at age 65. |
| 20 years | 5 years | Jan 1, 2040 | Jan 1, 2040 | At work end, age 60 + 25 total years = 85. |
| 30 years | 0 | Jan 1, 2050 | Jan 1, 2050 | The entered work continues beyond eligibility, so the displayed date follows the chosen work period. |

With the default salary of $32,136 and five years of Tier 2 State General Plan 3 credit, replacement is 12.50%, annual pension is $4,017.00, and monthly pension is $334.75.

## Comparison Chart

The chart shows monthly benefits for fixed total-credit values: 0, 1, 2, 3, 4, 5, 10, 15, 20, 25, 30, 35, and 40 years. Each row uses the selected salary, plan, tier, and cap. Row labels already represent total credit; optional credit is not added again. The chart compares benefit amounts and does not calculate a separate eligibility date for each row.

## Scope and Limitations

- One coverage plan and one tier are modeled at a time.
- No survivor-option reductions, taxes, COLA, salary growth, inflation adjustments, early-retirement reductions, mixed-plan service, or reciprocity are modeled.
- The calculator does not verify credited service, employer coverage, purchases, refunds, reentry history, or plan-specific service enhancements.
- ERB is a separate system. Judges, magistrates, legislators, and volunteer firefighters are not supported.
- Salary and date examples are illustrative. A blank eligibility date means either insufficient credit, invalid inputs, or a plan requiring individual confirmation; read the accompanying explanation.
- No member account, authentication, external JavaScript, analytics, or browser storage is used by the calculator. Entered values remain in the page and are not submitted. Hosting providers may process normal web-request information, and opening source links visits external sites.

## Sources and Review Status

The application cites these PERA resources:

- [December 2025 Retirement Kit](https://www.nmpera.org/assets/uploads/forms-kits-handbooks/RetirementKit_December2025.pdf)
- [Actuarial Plan Provisions](https://www.nmpera.org/assets/uploads/downloads/NewMexicoPERA23.pdf)
- [Tier 1 Eligibility](https://www.nmpera.org/members/retirement/retirement-eligibility-tier-1/)
- [Tier 2 Eligibility](https://www.nmpera.org/members/retirement/retirement-eligibility-tier-2/)
- [Member FAQ](https://www.nmpera.org/members/members-faqs/)

The page labels its rules snapshot November 2026. That label is not evidence of official review or confirmation that the sources remain current. Before relying on or broadly promoting the tool, review its factors, caps, eligibility routes, purchased-credit treatment, and date conventions with PERA. Documentation prepared December 2, 2026.

## Development and Publishing

Edit `pera-calculator.html`; there are no package dependencies or build steps. For an optional local HTTP preview, run `python3 -m http.server 3000` from this directory and open the calculator through that local server. Opening the downloaded HTML directly also works in a normal browser.

GitHub Pages is intended to deploy from `main`, using the repository root (`/`). In repository Settings → Pages, select **Deploy from a branch**, **main**, and **/ (root)**. Pages availability for a private repository depends on the account's GitHub plan. Publishing a public Pages site can expose its site files even while the repository stays private.

Push updates to `main` to refresh the site. Keep the calculator's default salary in both the HTML input and Reset to Example handler synchronized, and update this README when calculation assumptions change. The repository does not currently include an automated test runner or a license granting reuse rights.

# HR Tools — Manual Regression Checklist

Branch: feature/hr-tools-legal-accuracy-2027

These are manual browser checks for the two public HR tools. They are not a substitute for legal review or full browser/device QA.

## 1. Kalkulator Hak Pekerja

### Neutral starting state
- Open the page in a fresh browser profile or clear the tool's localStorage keys (kalkPesangon and kalkUM).
- Confirm dates, wage amounts and leave balances are not prefilled with illustrative employee data.
- Confirm the minimum-wage period table starts with one blank row rather than historical example periods.
- Confirm an empty form does not display a seemingly real entitlement amount.

### PKWT compensation history
- Select PKWT and enter a valid start/end date and monthly wage.
- Confirm accrued compensation is calculated as months of service / 12 × monthly wage.
- Enter a prior compensation payment for the same period; confirm it is deducted, never producing a negative balance.
- Enter prior payment greater than accrued amount; confirm the result is zero and a review warning appears.
- Verify that prior payments relate to the same employment period before relying on the result.

### Micro/small business PHK
- Select PKWTT and mark the employer as a micro/small business.
- Confirm the calculator does not apply standard severance/UPMK/separation-pay multipliers automatically.
- Confirm the result warns that amounts are based on agreement under Article 250 of Law 27/2026 and that entered UPH components also require document review.

### Minimum-wage shortfall and late-payment penalty
- With the late-payment option enabled, test delays of 3, 4, 8, 9 and 33 days. Expected daily-penalty components: 0%, 5%, 25%, 26% and capped at 50% respectively.
- Test a delay extending beyond one calendar month; confirm a warning says statutory interest under Article 61(1)(c) of Government Regulation 36/2021 is additional and not included in the displayed total.
- Confirm the result is labelled provisional when that interest may apply.
- For micro/small businesses, confirm the comparison floor is 50% of the applicable minimum wage under Article 144(3), and that the agreed wage may be higher.

## 2. HR & Peraturan Perusahaan Checker

- With at least 10 workers, no applicable PKB, and a PP in place, confirm the checker asks about all five minimum contents in Article 179(1): employer rights/obligations, worker rights/obligations, working conditions, company rules, and validity period.
- With a valid PKB, confirm PP-only checks are suppressed but the wage structure/scale and HR practice checks remain.
- Confirm the wage structure/scale question accepts attachment in either PP or PKB.
- Confirm overtime question expressly includes worker consent, written/digital employer order, applicable limits and overtime pay.
- Confirm micro/small business wage question recognises the agreed-wage regime and 50% statutory floor.
- Complete the checklist with findings. Confirm the output describes them as preliminary indicators and does not conclude that the entire PP is invalid or will be rejected.
- Complete the checklist without findings. Confirm the output does not certify legal compliance.
- Confirm the copied result includes the relevant check area and a non-final-result disclaimer.

## Release gate
Before merging: test on desktop and mobile browsers, test all form branches, inspect actual legal text and current implementing regulations, and verify that form submissions and privacy disclosures behave as intended.

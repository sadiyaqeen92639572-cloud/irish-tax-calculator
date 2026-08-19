# Irish Pay Calculator

Free calculators for Ireland 2026: take-home pay (PAYE/USC/PRSI), statutory redundancy pay, and self-employed tax (PRSI Class S).

Static site, no build step, no framework — each page is a self-contained HTML file with inline CSS and vanilla JS. All calculation runs client-side.

## Sources

- PAYE / USC / tax credits: Revenue.ie
- PRSI Class A / Class S rates: gov.ie / Department of Social Protection
- Statutory redundancy formula: Workplace Relations Commission

## Key detail: PRSI mid-year rate change

Employee PRSI Class A rises from 4.20% to 4.35% on 1 October 2026. The salary calculator (`index.html`) applies the correct rate automatically based on the pay date entered — see `getPrsiRate()` in the inline script. Tracked in `/changelog/`.

Site: https://irishpaycalculator.com/

## Free Companion Tools

[Irish Take-Home Pay Snapshot](https://sadiyaqeen92639572-cloud.github.io/irish-take-home-snapshot/) — a quick single-input estimate of net annual pay (PAYE/USC/PRSI) for a single person on standard credits. Powered by [Irish Pay Calculator](https://irishpaycalculator.com/), which adds hourly/bonus modes, redundancy, self-employed tax, and the mid-year PRSI rate change.

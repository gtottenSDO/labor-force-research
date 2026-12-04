# Colorado Labor Force: Evidence and Analysis

This repository contains an email support brief and detailed analysis of Colorado's labor force, age composition, and migration. The detailed analysis is research groundwork for a separate future whitepaper, not an email draft.

## Published page

The email support brief is published at https://gtottensdo.github.io/labor-force-research/. In the repository's Pages settings, set the build source to **GitHub Actions** and run the **Publish Quarto analysis** workflow to publish the rendered brief.

## Documents

- [Email support brief](email-support.qmd)
- [Detailed analysis source and whitepaper groundwork](talent-and-shrinking-labor-force.qmd)
- [Published net migration by age report](https://gtottensdo.github.io/co-netmig-by-age-gt/netmig-by-age.html) and [interactive dashboard](https://gtottensdo.github.io/co-netmig-by-age-gt/dashboard.html)

## Render

With Quarto and R installed, render the email brief from the repository root. Render the detailed analysis separately with `sdotools` configured for the `gtotten` database user. `sdotools::sdo_db_connect()` reads the password from the Windows Credential Manager through `keyring`; an ODBC DSN is not required.

```sh
quarto render talent-and-shrinking-labor-force.qmd
```

Render the brief with `quarto render email-support.qmd`. Its HTML embeds supporting resources for straightforward sharing. The detailed Colorado analysis requires the configured SDO database connection. GitHub Pages serves the committed static brief and does not run the analysis.

The analysis references the [Colorado net migration by age project](https://github.com/gtottenSDO/co-netmig-by-age-gt), including its [published comparison data](https://raw.githubusercontent.com/gtottenSDO/co-netmig-by-age-gt/main/output/netmig-comparison.csv).

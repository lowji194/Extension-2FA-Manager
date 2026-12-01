# 2FA Manager for Google Sheets

A Google Apps Script utility and packaged browser client for maintaining a personal two-factor authentication inventory in a private Google Sheet.

[Tiếng Việt](README-VI.md) · [Issues](https://github.com/lowji194/Extension-2FA-Manager/issues)

> [!WARNING]
> TOTP seeds are sensitive authentication credentials, not ordinary spreadsheet data. This project is an experimental utility and is not an audited authenticator or credential vault. Prefer a dedicated authenticator for real accounts.

## Project overview

| Component | Purpose |
| --- | --- |
| Update2FA.gs | Google Apps Script backend for the inventory |
| 2FA_Manager-Sheet.zip | Packaged client |
| README-VI.md | Original Vietnamese documentation |

The script initializes and formats a worksheet, maintains entry IDs and implements inventory operations. The packaged client is a separate distribution; inspect its source before loading it.

## Features

- Initialize a structured inventory with ID, name, website and 2FA entry fields.
- Add, list and remove entries through the existing Apps Script implementation.
- Automatically maintain row numbering and spreadsheet formatting.
- Use a Google Sheet under your own account for experimental workflows.

## Evaluation

For development, create a private test spreadsheet containing dummy entries only. Open Extensions > Apps Script and inspect Update2FA.gs. Review the configured access controls, then run a test using synthetic data. Do not reuse example authorization values or existing deployment URLs from historical documentation.

## Security checklist

- Keep the spreadsheet and any deployment restricted to authorized users.
- Do not publish a web endpoint that returns real authentication seeds.
- Rotate exposed authorization credentials and remove old deployments.
- Never commit real spreadsheet exports or 2FA seeds to Git.
- Do not assume that a shared secret in a URL is sufficient authentication.

## Troubleshooting

If initialization fails, check the Apps Script execution history and spreadsheet authorization. Verify the expected worksheet and column names. When diagnosing the client, use dummy data and sanitize all logs.

## Contributing

Report issues with a reproducible test case using fictional entries. Include the Apps Script error and client version, if relevant, but never share authentication secrets.

## Detailed worksheet behavior

On the first run, the script creates the expected header row when needed:

| Column | Meaning |
| --- | --- |
| ID | Sequential entry identifier |
| Name | User-supplied display name |
| Website | Associated website |
| TwoFA_Code | Sensitive authentication material; use dummy values for evaluation |

The existing sheet is reused when the expected header is already present. The implementation reapplies table formatting (borders, centered text and header styling) and renumbers IDs after additions or deletions.

## Client and backend configuration

The packaged client and Apps Script implementation have an authorization setting and a deployment URL. The historical README included example values for these; do not reuse them or publish a deployment that exposes authentication seeds. Evaluate with a private spreadsheet and fictional data only.

The backend contains add, delete and list operations. Delete can match an ID or a code, and listing returns structured entry records. A public list endpoint for authentication seeds would be a significant security risk, so the production deployment should be redesigned around authenticated access and a dedicated secrets store before real use.

## Original installation flow

Create a private Google Sheet, open Extensions > Apps Script, create a project, add Update2FA.gs and save the script. Inspect authorization and sheet initialization before running it against a test spreadsheet. The archive is distributed separately from the backend and should be reviewed before installation.

## Licensing

No standalone license is included in this repository at the time of review. Public availability does not imply a license to redistribute the code. Contact the maintainer for licensing questions.

Maintained by [lowji194](https://github.com/lowji194).

## Support the project

If this project is useful, consider starring the repository, reporting issues or supporting ongoing development.

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<p align="center">
  <a href="https://theloi.io.vn/pay/"><img src="https://raw.githubusercontent.com/lowji194/lowji194/main/assets/donate-card.svg" width="100%" alt="Support TheLoi — PayPal, VietinBank, USDT (BEP20)"></a>
</p>

- **PayPal:** `theloi194@gmail.com`
- **VietinBank:** `0963159294` — Nguyễn Thế Lợi
- **USDT (BEP20):** `0x51b43240b2f863a4c3697c710819814c8b39b158`
- **Donate Page & QR:** [theloi.io.vn/pay](https://theloi.io.vn/pay/)

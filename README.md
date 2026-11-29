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

## Licensing

No standalone license is included in this repository at the time of review. Public availability does not imply a license to redistribute the code. Contact the maintainer for licensing questions.

Maintained by [lowji194](https://github.com/lowji194).

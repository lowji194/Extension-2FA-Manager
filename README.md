# 2FA Manager for Google Sheets

A Google Apps Script utility for maintaining a personal inventory of two-factor authentication entries in a Google Sheet.

[Tiếng Việt](README-VI.md)

## Overview

The project contains Update2FA.gs and an optional packaged client. The script prepares a sheet with ID, Name, Website and TwoFA_Code columns and supports adding, listing and deleting entries.

## Setup

Create a private Google Sheet, open Extensions > Apps Script, and review Update2FA.gs before adding it to the project. Configure the script and optional client for your own account only.

## Security considerations

TOTP seeds are sensitive credentials. Do not store real seeds in a shared sheet, expose the script publicly, or reuse sample authorization keys. Restrict access to your own account and use a dedicated password manager or authenticator for production secrets. Never include credentials in issue reports.

This is an experimental utility, not an audited credential vault.

## Support

Report reproducible issues through GitHub. Maintained by [lowji194](https://github.com/lowji194).

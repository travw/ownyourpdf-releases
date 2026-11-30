# OwnYourPDF Releases

Public Windows x64 releases, SHA-256 checksums, changelog, and issue tracker for [OwnYourPDF](https://ownyourpdf.com).

## Links

- **Latest Release:** [github.com/travw/ownyourpdf-releases/releases/latest](https://github.com/travw/ownyourpdf-releases/releases/latest)
- **Website:** [ownyourpdf.com](https://ownyourpdf.com)
- **CLI Documentation:** [ownyourpdf.com/cli.html](https://ownyourpdf.com/cli.html)
- **Issue Tracker:** [github.com/travw/ownyourpdf-releases/issues](https://github.com/travw/ownyourpdf-releases/issues)
- **Support:** [support@ownyourpdf.com](mailto:support@ownyourpdf.com)

## What's in each release

- **`OwnYourPDF-<version>-win-x64-setup.exe`** — Authenticode-signed Windows x64 installer. Installs per-user by default with no admin/UAC prompt required (all-users mode optional for managed IT), registers Windows "Open with" for `.pdf`, and bundles the `oyp.exe` CLI under `cli\`.
- **`ownyourpdf-<version>-win-x64.zip`** — Self-contained portable Windows x64 archive. Extract anywhere and run `ownyourpdf.exe` or `cli\oyp.exe` with no installer required.
- **`SHA256SUMS.txt`** — Lowercase SHA-256 checksums for every file published in the release.

## Verify downloads

Download `SHA256SUMS.txt` alongside your installer or portable archive, then verify in PowerShell:

~~~powershell
# Compare the downloaded installer SHA-256 against SHA256SUMS.txt
(Get-FileHash .\OwnYourPDF-1.0.0-win-x64-setup.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt

# Check the Windows Authenticode code signature
Get-AuthenticodeSignature .\OwnYourPDF-1.0.0-win-x64-setup.exe
~~~

After installing or extracting the portable archive, you can also verify the bundled CLI build digest offline:

~~~powershell
.\cli\oyp.exe version --check
~~~

## Trial & Licensing

- **90-day offline trial:** Every calibration, CAD snap, measurement, markup, and save tool is unlocked offline for 90 days with no account, login, credit card, or telemetry. After 90 days, opening, viewing, zooming, navigating, and printing PDFs remain free forever.
- **One-time perpetual offline license:** **Solo Pro — $89** (1 user) or **5-Seat Shop Pack — $249** (up to 5 active users). Paste your offline `OYP1` key once under **Help > License**. Zero activation servers, zero renewals, zero outbound network connections. 30-day no-questions refund via [support@ownyourpdf.com](mailto:support@ownyourpdf.com).

See [CHANGELOG.md](CHANGELOG.md) for release history and [SECURITY.md](SECURITY.md) for security and integrity reporting.

## Reporting issues

- [File a Bug Report](https://github.com/travw/ownyourpdf-releases/issues/new?template=bug_report.md)
- [Submit a Feature Request](https://github.com/travw/ownyourpdf-releases/issues/new?template=feature_request.md)
- For confidential drawings, licensing help, or security disclosures, email [support@ownyourpdf.com](mailto:support@ownyourpdf.com).

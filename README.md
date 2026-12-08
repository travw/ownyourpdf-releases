# OwnYourPDF Releases

Public releases, SHA-256 checksums, changelog, and issue tracker for [OwnYourPDF](https://ownyourpdf.com).

- **Desktop App:** Windows 10/11 x64 (Authenticode-signed installer + portable `.zip`, both bundling `cli\oyp.exe`).
- **Standalone `oyp` CLI & stdio MCP Server:** Windows x64, Linux (`x64`, `arm64`), and macOS (`arm64`, `x64`) — self-contained with vendored stock PDFium and zero runtime dependencies.

## Links

- **Latest Release:** [github.com/travw/ownyourpdf-releases/releases/latest](https://github.com/travw/ownyourpdf-releases/releases/latest)
- **Website:** [ownyourpdf.com](https://ownyourpdf.com)
- **CLI Documentation:** [ownyourpdf.com/cli.html](https://ownyourpdf.com/cli.html)
- **Issue Tracker:** [github.com/travw/ownyourpdf-releases/issues](https://github.com/travw/ownyourpdf-releases/issues)
- **Support:** [support@ownyourpdf.com](mailto:support@ownyourpdf.com)

## What's in each release

Each unified release (starting with `v1.0.2`) ships seven archives alongside a single `SHA256SUMS.txt`:

- **`OwnYourPDF-<version>-win-x64-setup.exe`** — Authenticode-signed Windows 10/11 x64 installer. Installs per-user by default with no admin/UAC prompt required (all-users mode optional for managed IT), registers Windows "Open with" for `.pdf`, bundles `cli\oyp.exe` under `{app}\cli`, and adds `oyp` to `PATH` by default (opt-out checkbox in setup; cleanly removed on uninstall).
- **`ownyourpdf-<version>-win-x64.zip`** — Self-contained portable Windows x64 Desktop archive. Extract anywhere and run `ownyourpdf.exe` or `cli\oyp.exe` with no installer required.
- **`oyp-<version>-win-x64.zip`** — Standalone self-contained `oyp` CLI & stdio MCP server for Windows x64 (no Desktop app).
- **`oyp-<version>-linux-x64.tar.gz`** / **`oyp-<version>-linux-arm64.tar.gz`** — Standalone self-contained `oyp` CLI & stdio MCP server for Linux x64 and arm64.
- **`oyp-<version>-osx-arm64.tar.gz`** / **`oyp-<version>-osx-x64.tar.gz`** — Standalone self-contained `oyp` CLI & stdio MCP server for macOS Apple Silicon (`arm64`) and Intel (`x64`). macOS archives are currently unsigned — if Gatekeeper blocks launch, remove the quarantine attribute after extracting: `xattr -dr com.apple.quarantine ./oyp-<version>-osx-<arch>`.
- **`SHA256SUMS.txt`** — Lowercase SHA-256 checksums for all seven files published in the release.

## Verify downloads

Download `SHA256SUMS.txt` alongside your installer or archive, then verify before running.

### Windows (PowerShell)

~~~powershell
# Compare the downloaded installer SHA-256 against SHA256SUMS.txt
(Get-FileHash .\OwnYourPDF-1.0.2-win-x64-setup.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt

# Check the Windows Authenticode code signature
Get-AuthenticodeSignature .\OwnYourPDF-1.0.2-win-x64-setup.exe
~~~

After installing (or extracting the portable archive), verify the bundled CLI build digest offline:

~~~powershell
# If installed with default PATH option:
oyp version --check

# Or directly from an extracted portable archive:
.\cli\oyp.exe version --check
~~~

### Linux & macOS

~~~bash
# Linux: verify any downloaded archive against SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt

# macOS: verify any downloaded archive against SHA256SUMS.txt
shasum -a 256 -c --ignore-missing SHA256SUMS.txt

# Extract and verify the bundled build digest offline (example: Linux x64)
tar -xzf oyp-1.0.2-linux-x64.tar.gz
./oyp-1.0.2-linux-x64/oyp version --check

# macOS (unsigned archive): clear Gatekeeper quarantine if prompted
tar -xzf oyp-1.0.2-osx-arm64.tar.gz
xattr -dr com.apple.quarantine ./oyp-1.0.2-osx-arm64
./oyp-1.0.2-osx-arm64/oyp version --check
~~~

## Trial & Licensing

- **90-day offline trial:** Every calibration, CAD snap, measurement, markup, and save tool is unlocked offline for 90 days with no account, login, credit card, or telemetry. After 90 days, opening, viewing, zooming, navigating, and printing PDFs remain free forever.
- **One-time perpetual offline license:** **Solo Pro — $89** (1 user) or **5-Seat Shop Pack — $249** (up to 5 active users). Paste your offline `OYP1` key once under **Help > License**. Zero activation servers, zero renewals, zero outbound network connections. 30-day no-questions refund via [support@ownyourpdf.com](mailto:support@ownyourpdf.com).

See [CHANGELOG.md](CHANGELOG.md) for release history and [SECURITY.md](SECURITY.md) for security and integrity reporting.

## Reporting issues

- [File a Bug Report](https://github.com/travw/ownyourpdf-releases/issues/new?template=bug_report.md)
- [Submit a Feature Request](https://github.com/travw/ownyourpdf-releases/issues/new?template=feature_request.md)
- For confidential drawings, licensing help, or security disclosures, email [support@ownyourpdf.com](mailto:support@ownyourpdf.com).

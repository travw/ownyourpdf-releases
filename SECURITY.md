# Security Policy

## Reporting a Vulnerability

Please report security issues privately to **[support@ownyourpdf.com](mailto:support@ownyourpdf.com)** with `[Security]` in the subject line. Do not open a public GitHub issue for unpatched vulnerabilities.

## Offline-First Architecture

OwnYourPDF desktop and the bundled `oyp.exe` CLI make zero outbound network connections, upload nothing to the cloud, and collect zero telemetry.

## Verifying Release Integrity

Official Windows x64 binaries are published only on [github.com/travw/ownyourpdf-releases/releases](https://github.com/travw/ownyourpdf-releases/releases) with `SHA256SUMS.txt` and Windows Authenticode signatures.

~~~powershell
(Get-FileHash .\OwnYourPDF-1.0.0-win-x64-setup.exe -Algorithm SHA256).Hash.ToLowerInvariant()
Get-Content .\SHA256SUMS.txt
Get-AuthenticodeSignature .\OwnYourPDF-1.0.0-win-x64-setup.exe
.\cli\oyp.exe version --check
~~~

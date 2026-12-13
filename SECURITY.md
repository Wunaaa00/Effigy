# Security

## Reporting a problem

If you think you've found a security issue in Effigy, please report it privately using **[Report a vulnerability](https://github.com/Wunaaa00/Effigy/security/advisories/new)** rather than opening a public issue. Include what you found, how to reproduce it and which version of Effigy you're using. You'll get a reply as soon as possible, and a fix will be released before details are made public.

Problems with opening a particular picture file, such as a crash on a RAW, PSD or SVG file, count too: a file that can crash Effigy may be one that can do worse.

## Supported versions

Security fixes go into the latest release. Please keep Effigy up to date by installing new versions from the [Releases](https://github.com/Wunaaa00/Effigy/releases) page.

## Checking your download

Only download Effigy from this repository's Releases page. Each release lists the SHA-256 checksum of every file in `SHA256SUMS.txt`. To check a download, run this in PowerShell and compare the result:

```powershell
Get-FileHash .\EffigySetup-1.0.1.exe -Algorithm SHA256
```

## What Effigy can access

Effigy runs as your normal user account and never asks for administrator rights. It reads the files you open and writes the files you save, export or place, and keeps its settings, recent files and recovery copies in `%APPDATA%\Effigy`. Its pages are sandboxed, and the only files it can overwrite without asking are ones you chose in a Save or Open window during that session.

Its only internet connection is to GitHub, to ask whether a newer release is out (this can be turned off in Edit â€º Preferences). An update is downloaded only when you choose to, only from this repository's Releases page over HTTPS, and is checked against the SHA-512 checksum published with the release before it's installed.

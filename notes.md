## GOV.UK.Notify v1.0.1

A packaging and performance patch. No cmdlets, parameters or behaviour have changed — upgrading from v1.0.0 is safe and needs no changes to your scripts.

### Changed

- **Ships as a single compiled module** — the module now builds into one `GOV.UK.Notify.psm1` instead of dot-sourcing individual function files at import time. This speeds up module import and means only one file to verify when the module is code-signed. The source stays organised as one function per file for development; the build now compiles those into the single root module.

### Requirements

- PowerShell 7.2+ or Windows PowerShell 5.1 — no external dependencies.
- A GOV.UK Notify account and API key.

### Install / update

```powershell
# New install
Install-Module -Name GOV.UK.Notify -Scope CurrentUser

# Existing install
Update-Module -Name GOV.UK.Notify
```

### Documentation

[README](https://github.com/deanlongstaff/GOV.UK.Notify/blob/main/README.md) · [Examples](https://github.com/deanlongstaff/GOV.UK.Notify/blob/main/docs/examples.md) · [Cmdlet help](https://github.com/deanlongstaff/GOV.UK.Notify/tree/main/docs/help) · [Changelog](https://github.com/deanlongstaff/GOV.UK.Notify/blob/main/CHANGELOG.md)

> An independent, community-maintained module. Not produced or endorsed by the Government Digital Service. "GOV.UK Notify" is a service provided by GDS.

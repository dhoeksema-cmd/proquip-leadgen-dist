# ProQuip LeadGenerator

A Windows desktop tool that builds a qualified, geo-targeted list of commercial leads for ProQuip's service area, with rooftop-solar and site enrichment built in. Prepared by Hoeksema Labs for ProQuip International Ltd.

## Download

**[Download the latest installer](../../releases/latest)** (Windows, about 34 MB).

Direct link: [ProQuipLeadGenerator-Setup.exe](https://github.com/dhoeksema-cmd/proquip-leadgen-dist/releases/latest/download/ProQuipLeadGenerator-Setup.exe)

## Install

1. Download and run `ProQuipLeadGenerator-Setup.exe`.
2. Windows may show a blue **"Windows protected your PC"** screen. That is the normal prompt for a brand-new app that is not yet code-signed, not a virus warning. Click **More info**, then **Run anyway**.
3. Follow the installer, then launch **ProQuip LeadGenerator** from the Start menu.

## Verify the download (optional)

SHA-256: `38a376dc3d886423a3db9c0e033c147253788663b4538af50049f457a8900a5e`

To check it in PowerShell:

```powershell
Get-FileHash .\ProQuipLeadGenerator-Setup.exe -Algorithm SHA256
```

The value should match exactly.

## Good to know

* **Windows only.**
* The default mode is **keyless**: no API keys, sign-ups, or accounts are needed to run it.
* The default Google Maps discovery needs a machine that allows browser automation. On a locked-down or managed corporate PC it can be blocked. If that happens, switch `discovery.provider` to `osm` in `config.yaml` for a keyless, no-browser fallback.

---

This repository hosts the public installer only. The application source is maintained privately by Hoeksema Labs.

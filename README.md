# Kill P for Windows 10 and 11

**[Download KillP-Setup.exe](https://github.com/julianbouch11/killp-downloads/releases/download/v0.1.0-alpha.3/KillP-Setup.exe)** · 126 MB · [SHA-256](https://github.com/julianbouch11/killp-downloads/releases/download/v0.1.0-alpha.3/KillP-Setup.exe.sha256)

One installer for **Windows 10 21H2 or 22H2 and Windows 11 on x64 PCs**. You don’t need an account, a ZIP extractor or any commands.

**Unsigned alpha for testing.** Start on a spare PC. This build changes network settings and hasn’t completed testing on physical Windows hardware. If Windows blocks the file, stop and leave its security settings in place.

## Set up a new PC

1. Connect to Wi-Fi or Ethernet, open **KillP-Setup.exe** and approve the Windows administrator prompt.
2. Select **Install protection**. Wait for **Protected** and **10 of 10 required checks passed**.
3. Restart the PC. Open **Kill P Control Center** from Start and select **Check status**. Confirm all ten checks still pass before relying on the filter.

If Kill P is already installed, use **Check status** in the existing app. A successful download alone says nothing about protection.

## Keep administrative access separate

For everyday use, sign in with a **Standard** Windows account. Have a trusted person manage a separate, working administrator account and the recovery credentials. Verify that account works and the BitLocker recovery key is accessible before making account changes. This installer leaves account roles unchanged. Administrators retain control of the PC.

## What this build covers

Setup installs the local DNS filter, applies SafeSearch and browser policies and configures the service to start with Windows. The checks cover the Windows DNS service, installed files, network adapters, browser policies and live filtering. The December 17, 2026 domain snapshot is bundled. This build does not include the Mac’s local search classifier, image analysis or app restrictions.

[Release details](https://github.com/julianbouch11/killp-downloads/releases/tag/v0.1.0-alpha.3) · [Third-party notices and data sources](notices/)

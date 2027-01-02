# CleanEasy
**Clean your System Safely & Effortlessly!**

Official release repository for **CleanEasy** setup builds on Windows.

## Download
1. Go to [Releases](https://github.com/Sanjoy0077/CleanEasy-Releases/releases).
2. Download `CleanEasy-Setup.exe` from the latest release.
3. Run the installer and follow the prompts.

## System Requirements
- OS: Windows 10 / Windows 11 (64-bit)
- Storage: ~100 MB free space (adjust as needed)

## Safety & Verification
- If Windows SmartScreen appears on first run, click **More info → Run anyway** (until code-signed).
- Compare the SHA-256 hash from the release asset details before running:
  ```powershell
  Get-FileHash .\CleanEasy-Setup.exe -Algorithm SHA256

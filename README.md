# Pulse

Pulse is a health log for your own computer: daily entries, lab results, supplements and medications,
meals and shopping, and a one-page summary to take to an appointment. Your data stays on your computer.
There's no account, no cloud and no tracking.

> **Pulse is not medical advice.** Its targets, meal values and notes are general estimates that can be
> wrong or incomplete, and several have not been checked against a source. It does not check for drug
> interactions. Talk to a clinician before acting on anything in it. In a crisis in the US, call or text 988.

## Download

- **Windows 10 or 11:** [Pulse-Windows-Setup.exe](https://github.com/flemingkenneth-maker/pulse-releases/releases/latest/download/Pulse-Windows-Setup.exe)
- **Mac** (Apple silicon or Intel, macOS 11 or later): [Pulse-Mac.zip](https://github.com/flemingkenneth-maker/pulse-releases/releases/latest/download/Pulse-Mac.zip)

Ignore the files ending in `.sha256`: they're checksums Pulse uses to check its updates.

**Mac:** unzip, drag Pulse into Applications, open it, then go to System Settings → Privacy & Security and
click **Open Anyway** (needed once, because Pulse isn't registered with Apple).
**Windows:** run the installer; if Windows says it protected your PC, click **More info → Run anyway**.

## Your data

Kept in `~/Library/Application Support/Pulse` (Mac) or `%APPDATA%\Pulse` (Windows), with daily backups.
The files are not encrypted by Pulse: turn on FileVault or BitLocker. Removing the app leaves them in place.

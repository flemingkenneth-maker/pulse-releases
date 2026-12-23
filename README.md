# BlueSoil Health

BlueSoil Health (formerly Pulse) is a health log for your own computer: daily entries, a food diary, lab results, supplements and medications,
meals and shopping, and a one-page summary to take to an appointment. Your data stays on your computer.
There's no account, no cloud and no tracking.

> **BlueSoil Health is not medical advice.** Its targets, meal values and notes are general estimates that can be
> wrong or incomplete, and several have not been checked against a source. It does not check for drug
> interactions. Talk to a clinician before acting on anything in it. In a crisis in the US, call or text 988.

## Download

- **Windows 10 or 11:** [Pulse-Windows-Setup.exe](https://github.com/flemingkenneth-maker/pulse-releases/releases/latest/download/Pulse-Windows-Setup.exe)
- **Mac** (Apple silicon or Intel, macOS 11 or later): [Pulse-Mac.dmg](https://github.com/flemingkenneth-maker/pulse-releases/releases/latest/download/Pulse-Mac.dmg)

Ignore the files ending in `.sha256`: they're checksums BlueSoil Health uses to check its updates.

**Mac:** open the disk image, drag **BlueSoil Health** onto Applications and open it from there. Already have the old app, called **Pulse**? Quit it and move it to the Trash first. Your data stays. If your Mac asks, click **Open**. BlueSoil Health is signed with an
Apple Developer ID and checked by Apple.
**Windows:** run the installer; if Windows says it protected your PC, click **More info → Run anyway**.

## Updates

BlueSoil Health checks once a day for a newer version and shows **Install and restart** on the Today screen; your data isn't
touched. The check asks GitHub for the latest version number and sends none of your data. You can turn it off under
About › Updates.

## Food diary

Search comes with a few dozen foods, and you can add your own. For thousands more, download USDA's free
**SR Legacy** (JSON) file or the full CSV download and load it from the bottom of the Food diary. It stays on your computer.

## Privacy

BlueSoil Health doesn't send us your health log: [privacy policy](https://williamandsimon.com/pulse-privacy).

## Your data

Kept in `~/Library/Application Support/Pulse` (Mac) or `%APPDATA%\Pulse` (Windows), with daily backups.
BlueSoil Health asks for your agreement first, then encrypts your log, backups, imported files and documents on your computer. Save the recovery code it gives you. About › Delete everything removes it all. Removing the app leaves them in place.

<div align="center">

# IQRAA · اقرأ

**Offline desktop management system for Quran and education centers, with an Arabic right-to-left interface**

![Version](https://img.shields.io/badge/version-0.4.0-1e88e5)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D6)
![Java](https://img.shields.io/badge/Java-Swing-orange)
![Database](https://img.shields.io/badge/database-SQLite-003B57)
![License](https://img.shields.io/badge/license-Proprietary-red)

[**Download for Windows**](../../releases/latest) · [Release notes](docs/RELEASE_NOTES_v0.4.0.md) · [License](LICENSE)

</div>

![IQRAA dashboard](screenshots/01-dashboard.png)

> This repository is a **product showcase**. IQRAA is proprietary software and its source code is not published here.

## Overview

IQRAA brings the daily administration of a center into one application: students and guardians, study groups, attendance, fees, staff and payroll, accounting, inventory, and daily reports. Data is stored locally on the PC, and the application works without a server or an internet connection.

## Key features

- **Students and groups:** student and guardian records, group membership, teacher assignment, and graduate follow-up.
- **Attendance:** present and absent views for students, staff attendance, weekly days off and holidays.
- **Fees:** monthly invoices, discounts and exemptions, payments and reversals.
- **Staff and accounting:** salary history, partial salary payments, income, expenses and a treasury ledger.
- **Inventory and books:** stock movements, book issuing and low-stock indication.
- **Reports:** daily attendance and general reports, PDF archive with revisions, system-printer support, and editable parent fee notices (PDF and RTF).
- **Arabic search:** tolerant of hamza, diacritics, taa marbuta and alif maqsura variations.
- **Data protection:** verified backups, optional USB copy and a recovery procedure.
- **Wrong-clock safeguards:** detects several kinds of incorrect PC date and lets the director correct it.

## Screenshots

All names, phone numbers and amounts shown are fictional. The images were captured from version 0.4.0 running in a Linux virtual display, so fonts and rendering may differ slightly on Windows.

| Students | Attendance |
|---|---|
| ![Students screen](screenshots/02-students.png) | ![Attendance screen](screenshots/03-attendance.png) |

| Fees and payments | Accounting |
|---|---|
| ![Fees screen](screenshots/04-fees.png) | ![Accounting screen](screenshots/05-accounting.png) |

| Reports |
|---|
| ![Reports screen](screenshots/06-reports.png) |

## Technology

| Area | Technology |
|---|---|
| Language and UI | Java (Java 8 language level), Swing |
| Database | SQLite (SQLite JDBC 3.44.1.0) |
| Bundled runtime | BellSoft Liberica 21 |
| Packaging | Windows EXE installer |

## System requirements

- 64-bit (x64) Windows. Windows 10 or 11 is recommended.
- Administrator rights to install.
- About 200 MB of free disk space for the program, plus space for data and backups.
- No separate Java installation: the runtime is included.
- A Windows printer, only if you want to print.

> **Compatibility status:** automated tests were run on Linux. Installation, printing and USB backup have not yet been formally verified on Windows. 32-bit Windows is not supported by this installer.

## Download and installation

1. Open the [latest release](../../releases/latest) and download `IQRAA-0.4.0.exe`.
2. Optional but recommended: check the file in PowerShell and compare the result with the checksum in the release notes.
   ```powershell
   Get-FileHash .\IQRAA-0.4.0.exe -Algorithm SHA256
   ```
3. Run the installer. It is **not code-signed**, so Windows SmartScreen may warn about an unknown publisher. Continue only if the file came from this repository and the checksum matches.
4. Follow the setup steps, then start IQRAA from the desktop or Start menu shortcut.

Before upgrading an existing installation, make a manual backup from inside the application.

## Data and backups

- Data lives in `C:\ProgramData\IQRAA\` (`db`, `backups`, `reports`, `logs`, `recovery`), separate from the program files.
- Automatic local backups run at application start, with daily, weekly and monthly retention (14 / 8 / 12 by default).
- Backups are verified with a test restore and integrity checks.
- An optional registered USB drive can hold an external copy. A copy on the same disk does not protect against disk failure.
- The database is not encrypted and the application has **no login or lock screen**. Protect the PC with a Windows password and keep backup drives in a safe place.

## Current limitations

Excel export, receipt printing, monthly closing and monthly reports, inventory reports and an application lock are not implemented. Text inside generated PDF reports cannot be searched or selected.

## Version

Current version: **0.4.0**. See the [release notes](docs/RELEASE_NOTES_v0.4.0.md).

## License

Copyright © 2026 Shaher. All rights reserved. This is proprietary software; see [LICENSE](LICENSE). Third-party components keep their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Developer and contact

Developed by **Shaher**. For questions, licensing requests or bug reports, [open an issue](../../issues). Issues are public: never attach databases, backups, reports or screenshots containing personal information.

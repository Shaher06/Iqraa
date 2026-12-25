# IQRAA 0.4.0

## What's new
- Reports section: daily attendance and general reports, PDF archive with revisions, printing, and editable parent fee notices.
- Absent and present views on the attendance screen, plus staff attendance.
- Arabic search that tolerates common spelling variations.
- Fixed an error that could stop a payment from being recorded (duplicate receipt numbers).
- Clearer database error messages.
- Automatic archiving of missed daily reports and a reminder on exit.

## Install (Windows x64)
1. Download `IQRAA-0.4.0.exe` below.
2. Verify it: `Get-FileHash .\IQRAA-0.4.0.exe -Algorithm SHA256`
3. Run it. Administrator rights are required. Java is included.
4. Upgrading? Make a manual backup in IQRAA first.

**SHA-256**
```
f0963e9d67a43bb1a8e2cdbb1a275d2f7d3182ac19f1ab22a551c39cea486043
```

## Please note
- The installer is not code-signed, so SmartScreen may warn you.
- Not yet formally verified on Windows, a physical printer or a real USB drive. Test with non-critical data first.
- No Excel export, receipt printing, monthly closing or application lock yet.
- The "Source code" archives that GitHub adds to releases contain only this showcase's documentation and images, not the application source.

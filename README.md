# ساعاتي · Overtime tracker

Installable phone app (PWA): punch in / punch out, overtime hours and their value, monthly Excel sheet.

- Open https://elsaiedharfoush14.github.io/overtime/ in Safari, Share, Add to Home Screen.
- Data stays on the phone (localStorage). Settings has a JSON backup / restore.
- Contract details are typed in the app on first open; none are stored in this code.
- Rules: OT hour = basic / 30 / contract hours x 1.5 (Saudi Labour Law Art. 107). Working day: hours after the break minus contract hours. Rest day or public holiday: all hours. Break deducted when the shift is longer than 5 hours.

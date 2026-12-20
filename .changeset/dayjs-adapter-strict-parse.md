---
"@salt-ds/date-adapters": patch
---

Fixed the Day.js adapter parsing an out-of-range date as a different date instead of reporting it as invalid. `parse("31 Nov 2023", "DD MMM YYYY")` returned 1 Dec 2023, and `parse("11/13/2023", "DD/MM/YYYY")` returned 11 Jan 2024, where the date-fns, date-fns-tz, Luxon and Moment adapters all report an invalid date. Parsing is now strict, so trailing characters after the format are rejected too.

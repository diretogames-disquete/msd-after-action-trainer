# Marjory Stoneman Douglas After-Action Trainer

An interactive learning tool built on the report of the **Marjory Stoneman Douglas High School Public Safety Commission** (November 1, 2019). It is for patrol officers and deputies, school resource and safe-school officers, 911 dispatch, school staff, threat assessment and mental health teams, supervisors and commanders, policy makers, fire/EMS, and parents, students and citizens.

> **Content advisory.** This material describes the February 14, 2018 shooting at Marjory Stoneman Douglas High School in Parkland, Florida, in which 14 students and 3 staff members were killed and 17 people were wounded. If this topic is hard for you, free and confidential support is available 24/7: call or text **988** (Suicide & Crisis Lifeline).

## What it does
- **Role-weighted training:** you pick from nine roles, and the questions and recommendations are weighted toward what each role will face.
- **Eight modules** built from the report's chapters:
  1. Building 12
  2. Warning Signs
  3. Go to the Threat
  4. One Call, One Channel
  5. Reunification and Notification
  6. Harden and Comply
  7. Connect the Dots
  8. Mental Health

  Each module has a brief, decision points (what would you do, before you see what happened), a check with confidence ratings, an apply step and a reflect step.
- **Building 12 replay:** an interactive floor plan of all three floors. It redraws the movement shown in the Commission's timeline video, published by FDLE.
  - You can follow the shooter from floor to floor and see the path he took.
  - The report's radio and 911 events play alongside in one feed, and the replay pauses at decision points.
  - Events taken from the video carry a **Commission video** badge, not a report page.
- **Practice and assessment:**
  - spaced, mixed review
  - a 25-question final check with a calibration chart
  - an action plan you can copy to your team
- **The full report, built in:** all 389 pages as an interactive reader.
  - A contents outline, reading progress and bookmarks.
  - Full-text search.
  - Export to PDF or PNG.
  - Every "MSDPSC p. N" citation in the trainer opens the report at that page.
  - Scanned appendix pages show machine-read (OCR) text, labelled as possibly containing errors.
- **In memory:** the 17 names, as the report's dedication lists them.

## Sources and evidence
- **Report content:** everything in the modules, decisions, questions, observations and recommendations comes from the Commission's report and carries its page number. Pages f1–f19 are the unnumbered front pages.
- **Outside material:** later trials, the building's demolition, other reviews, prevention resources and training programs appear only on the "Beyond the report" page. Each is marked **Outside source** and linked.
- **Naming:** the trainer never names the shooter in its own text. The report reader reproduces the report word for word.
- **The video:** the timeline video has no legend. Its marker colours are reproduced as drawn, not interpreted, and the video's clock differs from the report's.

## Use it
- **Online:** this repository is the site. It is static files with no build step, deployed on Vercel.
- **Offline:** [`download/MSD_After-Action_Trainer.html`](download/MSD_After-Action_Trainer.html) is the whole trainer and report in one file (about 38 MB). Open it in any browser; it needs no internet.

## Privacy
There are no accounts, cookies, analytics or third-party requests, and the fonts are self-hosted. Progress, bookmarks and your action plan stay in your own browser (`localStorage`).

## Notices
- **Not affiliated:** this is an independent study tool. It is not a product of the Commission, FDLE or the State of Florida, and is not endorsed by them.
- **The report:** the report and the timeline video are published by the Florida Department of Law Enforcement at [fdle.state.fl.us](https://www.fdle.state.fl.us/MSDHS/Home.aspx).
- **Fonts:** Barlow Condensed, IBM Plex Sans and IBM Plex Mono, under the SIL Open Font License 1.1.
- **Training use:** training material only. It does not replace agency policy, protocol or medical direction.

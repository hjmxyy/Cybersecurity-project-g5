# Cybersecurity Project — Group 5

**Module:** 03CIT4067 Cybersecurity Project
**Programme:** Higher Diploma in Cybersecurity (Testing and Compliance), HKCT
**Project title:** Design and Implementation of a Multi-Feature-Based Phishing Email Detection System for Small and Medium-Sized Enterprises

This repository is the working archive for Group 5. It holds the bi-weekly meeting records for the semester. The agenda and minutes of every meeting are filed here as original files, so the commit history itself dates each submission.

## Group members

| Member | Student No. | Role in the project |
| --- | --- | --- |
| Huang Kin Ming, William | 25531056 | Group leader; NLP engine |
| Shi Hau Yan, Jessie | 25532012 | PhishGuard — header and rule engine; semantic database |
| Hui Ka Tung, Troy | 25532528 | PhishGuardAI — URL engine |

## Repository structure

```
.
├── README.md
├── agenda-2026-10-06-Group5.pdf      Meeting 1 agenda
├── minutes-2026-10-06-Group5.pdf     Meeting 1 minutes
├── agenda-2026-10-20-Group5.pdf      Meeting 2 agenda
├── minutes-2026-10-20-Group5.pdf     Meeting 2 minutes
├── agenda-2026-11-03-Group5.pdf      Meeting 3 agenda
├── minutes-2026-11-03-Group5.pdf     Meeting 3 minutes
├── agenda-2026-11-27-Group5.pdf      Meeting 4 agenda
└── minutes-2026-11-27-Group5.pdf     Meeting 4 minutes
```

The working journal, the proposal and the source code of the three engines will be added in the same repository next semester; they are not filed here yet.

## Meeting records

| # | Date | Venue | Agenda | Minutes |
| --- | --- | --- | --- | --- |
| 1 | 2026-10-06 | MUC 507 | [agenda](agenda-2026-10-06-Group5.pdf) | [minutes](minutes-2026-10-06-Group5.pdf) |
| 2 | 2026-10-20 | MUC 507 | [agenda](agenda-2026-10-20-Group5.pdf) | [minutes](minutes-2026-10-20-Group5.pdf) |
| 3 | 2026-11-03 | MUC 507 | [agenda](agenda-2026-11-03-Group5.pdf) | [minutes](minutes-2026-11-03-Group5.pdf) |
| 4 | 2026-11-27 | MUC 507 | [agenda](agenda-2026-11-27-Group5.pdf) | [minutes](minutes-2026-11-27-Group5.pdf) |
| 5 | 2026-12-01 | MUC 507 | pending | pending |

Each minutes file records the points discussed, the lecturer's feedback, the decisions taken, and the action items with an owner and a deadline.

## File naming

Files follow the module convention `agenda-<date>-<GroupName>` and `minutes-<date>-<GroupName>`, with the date in ISO format (YYYY-MM-DD) and `Group5` as the group name, for example `agenda-2026-10-06-Group5.pdf`. Names are kept identical across the four records so that they sort in meeting order.

## How the archive is maintained

1. The agenda is sent to members before the meeting and to the lecturer on the meeting day.
2. The minutes are written from the notes taken during the meeting and uploaded within 48 hours.
3. Every action item carries an owner and a deadline, so the next meeting can check the previous one.
4. Each upload is a separate commit, and the commit timestamp is the dated evidence of on-time submission.

## Next step

Semester 2 continues the project from the proposal. The group is working on three items: combining the outputs of the three engines into one score, normalising URLs before scoring, and scoring datasets email by email instead of as a single concatenated file.
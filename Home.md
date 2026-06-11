Welcome to the spr26-Team-20 wiki!

Our project, **printimate**, will be a physical product that adds a real-world element to digital connections, by printing out messages in the real world.

# Objectives and Key Requirements
## Objective and Key Results
|          | Scores and Notes |
| :------- |  :------- |
| **O**: Help people feel physically connected to loved ones who are far away.     | **0.5 (On Track)** - we are progressing towards this as we develop our product.    |
| **KR1**: Research target users and figure out their needs and desires    | **0.7 (Delivered)** - we were very satisfied with our user information from previous assignments.   |
| **KR2**: Develop and release a product serving user needs    | **0.5 (On Track)** - this is in progress as we work on our project this quartrer     |

## Key Performance Indicators (KPIs)
|          | Details |
| :------- | :------ |
| **KPI1**: Number of messages sent per day     | Tracked implicitly through our message database, data can be fetched and visualized with internal tools.  |
| **KPI2**: Number of messages sent per app session | Tracked through our app client, with a "session" restarting whenever the user closes and re-opens the app.   |
| **KPI3**: Percentage of users returning after the first week   | Tracked implicitly through our message database, data can be fetched and visualized with internal tools.   |
| **KPI4**: Average number of friends per user | Tracked implicitly through the permissions table in our internal database.   |
| **KPI5**: Average app session length  | Time from app open to close, tracked by the app. Will exclude any periods of 5+ minutes of inactivity.   |

## KPI Measurements (Software Fair, June 10, 2026)
These figures were pulled programmatically from our production Firebase/Firestore database (project `printimate-44033`) using a read-only script over the `firebase-admin` SDK, across the full project window (May 6 – Jun 11, 2026: 21 messages from 9 active senders, 21 registered users, 5 printers).

| KPI | Measured Value |
| :------- | :------- |
| **KPI1**: Number of messages sent per day | 4.2 on active days (0.57 averaged across the full 37-day span) |
| **KPI2**: Number of messages sent per app session | Not instrumented this quarter (no session data stored) |
| **KPI3**: Percentage of users returning after the first week | n/a — eligible cohort too small (n=4) to be statistically meaningful |
| **KPI4**: Average number of friends per user | 0.38 connections per user (0.10 friended + 0.29 owned) |
| **KPI5**: Average app session length | Not instrumented this quarter (no session data stored) |

# Hardware Design
Printimate is a hardware-meets-software project. View our hardware design files in the [hardware](../blob/main/hardware) folder.

# Project Assignments
* View our Customer Discovery Summary [here](https://docs.google.com/document/d/19q8xZSPzy4ln_wAYknHT_6mT19C0axjWCRGPi0Knc1g/edit?usp=sharing)
* View our Product Requirements Document (PRD) [here](https://docs.google.com/document/d/1abcJ5cov9I65Eq6KA6SoiPtTqx5nRXXFQMGtPAG2Dus/edit?usp=sharing)
* View our [Midpoint Work Review Document](https://docs.google.com/document/d/1bKwySyToyaBQ4ERHLwNySAGNSAgqd_4zPjRs4hTCgzg/edit?usp=sharing), containing our test plan and user feedback.
**(PRD was last updated on 5/13 after the midpoint work review document)**

# Team Logo
<img src="https://github.com/StanfordCS194/spr26-Team-20/blob/main/logo.svg" width="300">

(potentially subject to change!)

# Team Theme Music
[My Printer is Great for Printing Things](https://open.spotify.com/track/0COEZo1IBhip2cxM23g6L2), by The Very Nice Interesting Singer Man

# Team Members
Member | Email | Skills | Personal Traits | Desired Growth | Weaknesses
--- | --- | --- | --- | --- | ---
Niklas Vainio ![alt](https://github.com/StanfordCS194/spr26-Team-20/blob/main/team_headshots/niklas.png) | niklasv@stanford.edu | Microcontrollers, some UI/Web dev, backend | Likes projects with a physical/hardware component  | Teamwork, planning a large project | Design skills, working in a chaotic environment
Luke McFall ![alt](https://github.com/StanfordCS194/spr26-Team-20/blob/main/team_headshots/luke.png)| lmcfall@stanford.edu | UI/UX design, backend engineer, graphic designer | Loves to make video games and build interfaces | Team project management | Firmware and hardware
Felipe Groff ![alt](https://github.com/StanfordCS194/spr26-Team-20/blob/main/team_headshots/felipe.jpg)| mbgroff@stanford.edu | AI/Machine Learning, Data analysis | Have fun coding sometimes | Frontend | Terrible memory and crumbles under lack of structure
Braedan | bshigley@stanford.edu |  Android/mobile engineering, backend, full-stack, computational biology | Loves EDM music and building things at the intersection of tech and medicine | Everything | Bad memory
Carlos ![alt](https://github.com/StanfordCS194/spr26-Team-20/blob/main/team_headshots/carlos.jpeg) | carloshz@stanford.edu | Microcontroller, firmware | Not strongly tied to opinions  | Everything | Does not do well in chaotic environments, Programming

# Links
* [Slack](https://stanford.enterprise.slack.com/archives/C0AS2956Q57)
* [Printimate API Specification](https://docs.google.com/document/d/1G2P1x-9cWQk_NpCUS9uK9D9J5pl0eyDH9ReBhVQhZmI/edit?usp=sharing)
# Palliative & End-of-Life Care Reporting Suite (Tableau)

I'm Fraser, a data analyst at Public Health Scotland. For the past year, my main piece of work has been building and developing a Tableau reporting suite that shows how people in Scotland use hospital and community services in the last months of their lives.

This repo is where I've documented that work: what I built, how it works, and how I checked it was right.

![Admissions Dashboard: Scotland-level example](dashboards/admissions/dashboard-screenshots/09-12-months-admissions-per-death.png)

**Video walkthrough:** coming soon
<!-- TODO: replace "coming soon" with the video walkthrough link once it's recorded -->

## At a glance

| | |
| --- | --- |
| **What it is** | Five linked Tableau dashboards on palliative and end-of-life care, built on linked hospital and death-record data |
| **My role** | Tableau development, calculated fields and parameters, QA and validation, and working within the R and SQL data preparation |
| **Tools** | Tableau, R, SQL |
| **Status** | Live on PHS's Discovery platform. Three case studies written up, two on the way |

<!-- TODO: add an Outcomes section here once the dashboard is published -->

## What I built

### [Admissions Dashboard](dashboards/admissions/README.md)

Rather than separate reports for every time window before death, I built one dashboard where users choose the window (7 days up to 12 months) and switch between admissions per death and average length of stay, with Scotland as a comparator throughout. It runs on 7 worksheets, 2 parameters and 19 calculated fields.

![Admissions Dashboard: 12 months before death, Average Length of Stay](dashboards/admissions/dashboard-screenshots/10-12-months-average-length-of-stay.png)

### [Last 6 Months of Life by Setting (MSG5)](dashboards/last-six-months-of-life-msg5/README.md)

This indicator is calculated upstream by another team, so my job was to present it clearly without changing their numbers. Users can flip between bed days and percentages across four care settings and drill down by council area.

![Last 6 Months of Life by Setting: Scotland-level overview](dashboards/last-six-months-of-life-msg5/dashboard-screenshots/01-L6MOL-Scotland-Level-Dashboard-Overview-Numbers.png)

### [Key Information Summary (KIS)](dashboards/key-information-summary/README.md)

I merged two separate dashboards, Accesses and Patients, into one. While finalising the combined data source, I found a geography lookup that was duplicating rows. Fixing it took the output from 95,714 rows to 95,644, with every valid record kept, and I reconciled the result against the original dashboards before sign-off.

![Key Information Summary: Scotland-level Accesses overview](dashboards/key-information-summary/dashboard-screenshots/02-KIS-Accesses-Scotland-Level-Dashboard-Overview.png)

### [Service Utilisation](dashboards/service-utilisation/README.md) (case study coming soon)

![Service Utilisation: Scotland-level overview](dashboards/01-Service-Utilisation-Scotland-Level-Dashboard-Overview.png)

### [Location of Death](dashboards/location-of-death/README.md) (case study coming soon)

![Location of Death: Scotland-level overview](dashboards/01-LOD-Scotland-Level-Dashboard-Overview.png)

## How I work

- I check everything. Totals are reconciled back to source, joins are tested for duplicates, and every refresh is validated before it reaches users.
- I build for the people using it. Most of the development came from regular stakeholder feedback, and each dashboard includes help and information screens so users know what they're looking at.
- I'm clear about what's mine. Much of the underlying analysis is team-owned, so each case study separates my contribution from the wider team's.

## What's not here, and why

The suite uses sensitive linked health data, so this repo only includes approved Scotland-level screenshots and descriptions of the methods. There's no patient-level data, no workbook files and no internal code.

---

Each case study has the full detail: methodology, Tableau implementation, calculated fields, parameters, worksheets, and validation and development history.

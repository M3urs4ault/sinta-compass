# SINTA COMPASS

**[Open SINTA COMPASS](https://electives-final-project.onrender.com/)** · [Print the campus poster](https://electives-final-project.onrender.com/poster)

<a href="https://electives-final-project.onrender.com/"><img src="docs/sinta-compass-qr.png" width="205" height="205" alt="Scan to open the SINTA COMPASS student guides"></a>

The **Centralized Online Manual for Procedures and Student Services** helps students at PUP Santa Maria, Bulacan plan a campus office visit. A student who loses an ID, for example, can search for “lost ID” and open one guide to see which office to visit, what to bring, what the replacement costs, and how long processing takes.

Group 2 built the manual for the BSIT pilot in ELEC IT-FE1. Its goal is for a student to find the right guide in under one minute, starting from a single campus QR code or web address.

## From a search to an office visit

[Jeremy Adduru](https://github.com/M3urs4ault) was Group 2’s main programmer, working on the web interface and Flask backend. A key lesson was to decide which guides are public before the browser searches them. That keeps the same visibility rules in place whether a student types a keyword or filters by office.

**Try it.** Search for `lost ID` and open the replacement guide. Check that the result names the Office of Student Services and shows the guide’s review status. Clear the search and filter by Registrar to check that the office filter works on its own.

<details>
<summary>Screenshot of the three-guide portfolio example</summary>

![Searching for lost ID returns Lost ID replacement at the Office of Student Services](https://m3urs4ault.github.io/docs/sinta.png)

[Try the local search example](https://m3urs4ault.github.io/#projects) or use the live app above for the full directory.

</details>

**Next improvement.** Show the date each office last verified its instructions so students can tell when a checklist was reviewed.

## What students can do

- Search by service, office, keyword, or wording in the steps. Combine a search with an office filter to narrow the results.
- Open a guide on a phone without installing an app or signing in. Each guide has a shareable link, requirements checklist, numbered steps, and office reminders.
- Continue to a partner system when the service requires a transaction. Group 1 manages appointment booking, Group 5 manages request tracking, and Group 3 manages Lost & Found. Each link becomes available when its destination is confirmed.

## Pilot coverage and review status

The collection covers 12 services across seven offices. Ten procedures await office review. Freshman admission and general clearance are drafts awaiting procedure details. Students can use the ten pilot guides while office approval is pending. Each carries an approval notice.

| Campus office | Services in the pilot |
| --- | --- |
| Admission & Registration Section | Freshman admission and PUPCET application |
| Office of Student Services | New ID, lost ID replacement, and Group 2's Excuse Letter Request |
| Registrar | Leave of absence and certifications |
| Administrative Office | Reservation of campus facilities |
| Academic Office | Changing or adding a subject and applying for an overload |
| Accounting Office | General clearance |
| Clinic | Emergency and non-emergency consultation |

## Run the Flask app

Flask serves the [student homepage](https://electives-final-project.onrender.com/) and the guide API together. The [printable poster](https://electives-final-project.onrender.com/poster) links students to the homepage.

From this repository folder, create a Python virtual environment and activate it:

```sh
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`. Then run:

```sh
python -m pip install -r requirements.txt
python -m flask --app app run
```

Open http://127.0.0.1:5000/. The public view includes approved guides and selected pilot guides. For a local team review, stop the server, set `SINTA_REVIEW=1` in the environment (`export SINTA_REVIEW=1` in Bash or `$env:SINTA_REVIEW="1"` in PowerShell), restart it and open http://127.0.0.1:5000/?preview=true. Keep review mode on a local test machine.

## How the combined app works

- Flask reads data/guides.json and supplies approved and selected pilot entries at /api/guides. The frontend searches and filters these entries locally. /api/offices lists every office even when no guides are approved.
- /api/links supplies partner destinations from data/links.json.
- /poster displays the printable QR poster. It requires a permanent siteUrl before printing.
- Edit guide content using [the content guide](docs/content-guide.md) and record signed approvals in [the validation log](docs/validation-log.md).

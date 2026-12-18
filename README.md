<div align="center">

# Artyom Koncha

### Full-stack developer: Python and FastAPI backends, Rust and C tools, Next.js and Flutter frontends

I build APIs, queues, integrations, data tools and the screens people use to operate them, and make sure they recover from failures on their own and show exactly what happened when they can't. Some hot paths are in Rust and C, where Python was too slow.

[**Send me your task**](mailto:artyom129.x@gmail.com?subject=Project%20estimate&body=Hi%20Artyom%2C%0A%0A1.%20What%20the%20system%20does%3A%0A2.%20What%20goes%20wrong%20or%20what%20you%20need%3A%0A3.%20Deadline%3A%0A%0AThanks) · [Telegram](https://t.me/arttyism) · [LinkedIn](https://www.linkedin.com/in/artyom-python-automation/) · [Portfolio site](https://artyom129.github.io/)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![C](https://img.shields.io/badge/C11-555555?style=flat-square&logo=c&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

I'm Artyom, based in Kazakhstan, and I take on project-based full-stack work: APIs and background jobs in Python, performance-critical tools in Rust and C, and the web and mobile front ends on top, in Next.js and Flutter. Everything below is public: open a project, read the code, run it, check the tests.

## Which of these is your problem?

| You are dealing with | After the project | Open an example |
|---|---|---|
| Webhooks and integrations that fail without anyone noticing | Every event is stored, retried and replayable. A failure shows up on a dashboard instead of in a customer complaint | [Backplane](https://github.com/artyom129/backplane), [api-webhook-reliability-monitor](https://github.com/artyom129/api-webhook-reliability-monitor) |
| Background jobs that get stuck or run twice | Duplicate jobs are blocked, failed ones retry on their own, and the queue recovers after a crash | [QueueForge](https://github.com/artyom129/queueforge), [OpsWeave](https://github.com/artyom129/opsweave) |
| A SaaS that needs accounts, plans and limits | Login, roles, API keys, quotas, billing webhooks and an audit log are in place and tested | [TenantForge](https://github.com/artyom129/tenantforge), [CohortSwitch](https://github.com/artyom129/CohortSwitch) |
| A data migration or import that has to be right | You get a verdict, a report and a patch plan instead of a row count and a hope | [SyncProof](https://github.com/artyom129/syncproof), [DataDrop-Guardian](https://github.com/artyom129/DataDrop-Guardian) |
| Your team doing the same work by hand in spreadsheets, PDFs and a CRM | The data is cleaned, validated and routed automatically, and your team works from one dashboard | [Invoice dashboard](https://github.com/artyom129/invoice-document-automation-dashboard), [LeadSignal HQ](https://github.com/artyom129/leadsignal-hq), [RelayDesk](https://github.com/artyom129/relaydesk) |
| A booking or scheduling product | Conflicts are caught before they reach a customer, with a mobile client on top | [SlotBridge](https://github.com/artyom129/SlotBridge) |
| Two exports that must match record by record, fast | A verdict, a diff report and a CI exit code. A 120,000-row check takes seconds | [driftcheck](https://github.com/artyom129/driftcheck) (Rust), [paymatch](https://github.com/artyom129/paymatch) (C core) |
| Access control or check-in that has to log every attempt | A decision service, a staff console and an audit trail, with migrations checked in CI | [NFC Pass System](https://github.com/artyom129/nfc-pass-system) |
| Stock in 1C does not match Ozon, Wildberries and the shelf | Every product matched by article, barcode or name, every gap priced in rubles, and a file 1C can import | [stockmatch](https://github.com/artyom129/stockmatch) |
| Logs that repeat the same error a thousand times | A handful of incidents, one alert each, an escalation when nobody picks one up, and a handover note for the next shift | [LogPulse Sentinel](https://github.com/artyom129/logpulse-sentinel) |

## Work you can open

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/syncproof"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/syncproof.jpg" alt="SyncProof screenshot" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/syncproof">SyncProof</a></b><br>
      Verdict on a data migration, record by record. Found all 65 planted changes in a test.<br>
      <sub>FastAPI · SQLite · 27 tests</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/steppe-fire-radar"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/steppe.jpg" alt="Steppe Fire Radar map" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/steppe-fire-radar">Steppe Fire Radar</a></b><br>
      Satellite fire hotspots in Kazakhstan, a 12-hour wind-driven spread forecast and the villages in its path. Kazakh, Russian, English.<br>
      <sub>Python · MapLibre · 89 tests</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/invoice-document-automation-dashboard"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/invoice.jpg" alt="Invoice dashboard screenshot" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/invoice-document-automation-dashboard">Invoice dashboard</a></b><br>
      Reads invoice data from PDFs and queues the uncertain ones for review.<br>
      <sub>FastAPI · PDF · 110 tests</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/stockmatch"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/stockmatch.jpg" alt="stockmatch screenshot" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/stockmatch">stockmatch</a></b><br>
      Reconciles 1C stock with Ozon, Wildberries and shelf counts. Every gap gets a price in rubles and a correction file for 1C.<br>
      <sub>FastAPI · Excel · 211 tests</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/logpulse-sentinel"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/logpulse.jpg" alt="LogPulse Sentinel overview" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/logpulse-sentinel">LogPulse Sentinel</a></b><br>
      Folds repeated log errors into incidents, escalates the ones nobody picked up and sends a shift handover to the chat.<br>
      <sub>FastAPI · SQLite · 101 tests</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/fullstack-poker"><img src="https://raw.githubusercontent.com/artyom129/artyom129/main/assets/poker.jpg" alt="Fullstack Poker screenshot" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/fullstack-poker">Fullstack Poker</a></b><br>
      Hold'em table with side pots and a showdown breakdown.<br>
      <sub>Next.js · FastAPI · 66 tests</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/driftcheck"><img src="https://raw.githubusercontent.com/artyom129/driftcheck/main/docs/check.svg" alt="driftcheck output" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/driftcheck">driftcheck</a></b><br>
      Reconciles two data exports record by record. A verdict, a diff report and a CI exit code, 159 times faster than the Python tool it was built to match, with the same answers.<br>
      <sub>Rust · rayon · 40 tests · Linux and Windows CI</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/paymatch"><img src="https://raw.githubusercontent.com/artyom129/paymatch/main/docs/screenshots/matched.png" alt="paymatch results" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/paymatch">paymatch</a></b><br>
      Links bank payments to the invoices they pay. The matching core is a C11 extension, 119 times faster than the Python version on the hardest cases.<br>
      <sub>Python · C11 · 50 tests · CI on 3 OS, Python 3.10–3.13</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/artyom129/nfc-pass-system"><img src="https://raw.githubusercontent.com/artyom129/nfc-pass-system/main/docs/screenshots/overview-en.png" alt="NFC Pass System overview" width="100%"></a>
      <br><b><a href="https://github.com/artyom129/nfc-pass-system">NFC Pass System</a></b><br>
      Registers NFC cards, decides at the gate whether a card may pass, and logs every attempt. EN, RU and KZ interface.<br>
      <sub>FastAPI · SQLAlchemy · Alembic · Next.js 15 · PostgreSQL · 48 tests</sub>
    </td>
  </tr>
</table>

Test counts for the other main projects: TenantForge 128, SlotBridge 121, QueueForge 40, CohortSwitch 56, SyncProof 27. The test counts above come from each project's README. Each project runs its tests in CI on every push.

## Notes from the work

- [A Windows volume serial that SQLite could not store](notes/windows-file-ids.md): why a log monitor lost its place on one disk and not on another, and how a test now catches it.

## How a project goes

1. You describe the task. Three lines are enough: what the system does, what goes wrong, and the deadline.
2. I reply with a price and a timeline for that task.
3. If there is existing code, I read it first and write tests around the parts I will touch.
4. I build the work with tests and CI, and show you a version you can run.
5. You get the code in your repository, a README, and notes on how the system behaves when things fail. A Docker setup comes with it where the project needs one.

Security checks are part of the build: outbound request limits, signed callbacks, encrypted secrets, hashed API keys and CSV exports that are safe to open in Excel.

## Questions people ask

<details>
<summary>How much does it cost?</summary>

I price each task separately. Describe it and I reply with a price and a timeline.

</details>

<details>
<summary>Can you work with code that already exists?</summary>

Yes. I start by reading it and writing tests around the parts I will change, so a fix does not break something that worked.

</details>

<details>
<summary>What do I have at the end?</summary>

Working code in your repository, tests that run in CI, a README with run instructions, and notes on what the system does when a dependency fails.

</details>

<details>
<summary>Can I check your work before writing to you?</summary>

Yes, that is why every project above is public. Each has a README, screenshots and a test suite you can run yourself. The main READMEs are in English, Russian and Kazakh.

</details>

---

<div align="center">

### Have a task like one of these?

Send three lines and I will reply with a price and a timeline.

[**Send me your task**](mailto:artyom129.x@gmail.com?subject=Project%20estimate&body=Hi%20Artyom%2C%0A%0A1.%20What%20the%20system%20does%3A%0A2.%20What%20goes%20wrong%20or%20what%20you%20need%3A%0A3.%20Deadline%3A%0A%0AThanks) · [Telegram @arttyism](https://t.me/arttyism)

</div>

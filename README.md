<h1 align="center">leads.local</h1>

<p align="center"><strong>A private lead tracker that finds businesses worth pitching, grades how much they need the product, and is where the calls get made.</strong></p>

<p align="center">
One list of prospects, graded by how badly they need a website — then worked by phone,
by letter, and tracked through to won or lost.
</p>

![Dashboard](docs/screenshots/dashboard.jpg)

> **This is a public showcase of the project.** It's here to show what leads.local does — the
> application source itself is private.
>
> **It isn't a public site.** leads.local is a single-operator tool that runs on a home LAN
> only, at `https://leads.local`. There is one user and no public sign-up — this repo exists
> to document the product, not to invite access to it.
>
> **Every name, lead and finding shown here is fake demo data**, seeded specifically for these
> screenshots. Nothing in this repo describes a real person or business.

---

## What it is

leads.local keeps a list of businesses worth pitching, finds their websites and contact
details, grades how much each one needs the product, and is the place calls and emails to
them are made and recorded. Two lists share the one app — realtors pitched BusyRealtor, and
pool companies pitched RoutePilot — switched from the top bar.

## The screens

- **Calls** — work the list by phone: one lead at a time, the number ready to dial, one tap to record how it went.
- **Leads** — the whole list, filtered and sorted, with everything known about the lead you click.
- **Pipeline** — where each lead stands, as a board.
- **Outreach** — write one letter and send it to chosen leads, a few at a time.
- **Dashboard** — the numbers: how many are worth pitching, reachable, contacted, due a call back.
- **Find leads** — saved searches that add new leads from the web, a licence register or Google listings.
- **Crawl log** — every website the crawler visited, and what happened there.
- **Do not contact** — everyone who must not be emailed or rung, and why.

## Calls

Work the list by phone: one lead at a time, the number ready to dial, notes and outcome
recorded with a single tap so the next call starts where this one ended.

![Calls](docs/screenshots/calls.jpg)

## Leads

The whole list — filtered by grade, stage, contact status and more — with everything known
about the lead you click sitting right beside it.

![Leads](docs/screenshots/leads.jpg)

## Pipeline

Where each lead stands, as a board: new, qualified, demo built, contacted, replied, meeting,
won, lost, disqualified.

![Pipeline](docs/screenshots/pipeline.jpg)

## Outreach

Write one letter, merge in the lead's details, and send it to a chosen batch — with a live
preview of exactly what lands in their inbox.

![Outreach](docs/screenshots/outreach.jpg)

## Find leads

Saved searches that bring in new leads on their own — from the web, a licence register, or a
places listing — so the list grows without manual digging.

![Find leads](docs/screenshots/find-leads.jpg)

## Crawl log

Every website the crawler visited, what it found there, and what it was and wasn't allowed to
collect.

![Crawl log](docs/screenshots/crawl-log.jpg)

## Do not contact

Everyone who must not be emailed or rung again, and why — checked before every send, not just
at the point someone asks.

![Do not contact](docs/screenshots/do-not-contact.jpg)

## Rules the code keeps

- **Do-not-contact is absolute.** Every email, export and call list is built by asking the
  suppression list directly — never by filtering it out after the fact.
- **A site that says "do not collect addresses" is obeyed.** A notice found on a crawled page
  suppresses any address taken from it.
- **The crawler is polite and stays off the LAN.** It identifies itself, obeys robots.txt,
  paces requests per host, and every URL is checked before it's followed.
- **Directories are never read.** A page that lists many businesses yields other people's
  contact details, not the lead's own.
- **People-search sites are never fetched or filed.**
- **Every contact says where it came from**, and the machine never guesses whose number it
  found — only a contact that carries the lead's own name is adopted automatically.

## Built with

Laravel 13 · Inertia 3 · Vue 3 · Tailwind 4 · Vite 8 · PHP 8.5 · MariaDB · Redis

---

<p align="center"><sub>Showcase repository — application source is private. All leads and findings shown are fake demo data.</sub></p>

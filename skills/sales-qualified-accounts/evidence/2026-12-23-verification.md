# Research My Accounts 6.2.0 — live verification

23 December 2026. Verified for five named companies, start to finish: fit, a
dated reason to act now, and one contact each with a work email checked the
same day. Not Customer-proven, and not evidence that any listed firm will buy.

This version reads news through ScrapeCreators' Google Search and pages through
Firecrawl Scrape. The tools it used before, and Findymail's optional title
search, are leaving Scrollport.

## Brief

A synthetic brief, run as a customer's agent would: supplier-invoice approval
software for UK businesses with many sites; deal-breakers "fewer than 5 sites"
and "outside the UK"; titles Finance Director, CFO, Chief Financial Officer,
Head of Finance or Financial Controller; exactly five companies, one of them
given by name only. The agent was treated as unable to read web pages itself,
so every page was a paid read. Quoted maximum $0.73. Run through one authorised
Scrollport connection over MCP.

## Result

Summary line: `2 of 5 ready · 3 not yet · 0 skipped · $0.37 · 5 min`.

| Firm | Verdict | Evidence |
| --- | --- | --- |
| 1, nurseries | Contact now | Bought another nursery, announced 27 Nov 2026 |
| 2, restaurants | Not yet | No event in the last 90 days |
| 3, restaurants | Not yet | An article dated 26 Nov 2026 reports a departure that happened in June, so it doesn't count |
| 4, cafés | Contact now | Moved its operations onto one platform, announced 12 Nov 2026 |
| 5, dental practices | Not yet | No event relevant to the offer in the last 90 days |

All five got a contact with a wanted title: four from the staff list and one
from the title search. One needed the second email lookup and one needed a
second person from the same list. All five addresses came back `ok` and are on
the company's own domain.

## What the run changed

The first draft searched news by company name and city. On two firms that
returned menus, opening hours and job adverts. Naming the trade and the kind of
event ("appoints", "acquires", "opens" and similar) returned dated news for the
same firms, so the Skill now asks for that form. The two discarded searches are
in the receipt.

## Checks

| Check | Result |
| --- | --- |
| At most three sources per company | Pass: company data, one news search with at most one item opened, and one own-site page each. Firms 1 and 2 also have the discarded search |
| Every Contact now card has a why now from the last 90 days, linked to a page that names the company | Pass: 27 Nov and 12 Nov 2026, each read on the article's own page |
| An event's own date decides, not the article's | Pass: firm 3 |
| No Source URL is a search-results link | Pass |
| One card per company with a verdict | Pass: 5 of 5 |
| CSV has the 18 documented columns | Pass |
| Spend within the quoted maximum | Pass: $0.367400 against $0.73 |
| About 10 minutes | Pass: 5 minutes from the first paid call to the last |
| Duplicate paid runs | None: 39 runs, 39 distinct run IDs |

## Receipt

| Step | Tool | Run ID | USD |
| --- | --- | --- | ---: |
| Website lookup, firm 5 | `hunter.domain-finder` | 050df3ba-89fc-4477-b766-cd7c9f9e2727 | 0.002500 |
| News search with a city, firm 1 (dropped form) | `scrapecreators.v1-google-search` | 0538b514-4f37-4e65-b89c-7f5081e64307 | 0.002700 |
| News search with a city, firm 2 (dropped form) | `scrapecreators.v1-google-search` | b1edca86-ccd0-41a1-bf05-47be859b2371 | 0.002700 |
| News search, firm 1 | `scrapecreators.v1-google-search` | 47b666dc-da2a-48b9-91c6-b5c72c33b1e8 | 0.002700 |
| News search, firm 2 | `scrapecreators.v1-google-search` | 2461fcd3-4a38-4de5-b5e3-e166b0aef9ab | 0.002700 |
| News search, firm 3 | `scrapecreators.v1-google-search` | 498f4903-8a2e-44a5-abf8-b1291ee47017 | 0.002700 |
| News search, firm 4 | `scrapecreators.v1-google-search` | 77790660-0dd3-4741-94a4-a80876553217 | 0.002700 |
| News search, firm 5 | `scrapecreators.v1-google-search` | b73add5d-e649-480c-896d-e6880c87cd5a | 0.002700 |
| Company data, firm 1 | `hunter.companies-enrich` | 5769586e-92a2-4891-85dd-4fe582e21156 | 0.006700 |
| Company data, firm 2 | `hunter.companies-enrich` | d5a65b51-bfcb-42a0-b83c-25f72071563a | 0.006700 |
| Company data, firm 3 | `hunter.companies-enrich` | 82c557f5-2b55-4d1f-a962-33629e4dcd40 | 0.006700 |
| Company data, firm 4 | `hunter.companies-enrich` | 78a30f02-57c3-4aee-81e1-21ce3e0d2b36 | 0.006700 |
| News item opened, firm 1 | `firecrawl.web-scrape` | addbd19e-f3f6-464e-b4fd-937570e33284 | 0.002500 |
| Own-site page, firm 1 | `firecrawl.web-scrape` | 2d9de44b-729d-4e91-81f8-6908bfb579d8 | 0.002500 |
| Own-site page, firm 2 | `firecrawl.web-scrape` | 6cb13148-4d6b-4c3b-8e6c-8f9780f49d3f | 0.002500 |
| News item opened, firm 3 | `firecrawl.web-scrape` | 36d81a2d-d9c2-413b-b124-09d4883c73b9 | 0.002500 |
| Own-site page, firm 3 | `firecrawl.web-scrape` | 42024db6-5688-442f-b07b-1801f5dca807 | 0.002500 |
| News item opened, firm 4 | `firecrawl.web-scrape` | 179add60-610e-4e7c-87df-cf66ebb315d3 | 0.002500 |
| Company data, firm 5 | `hunter.companies-enrich` | 5869aa8f-a8af-4230-b61b-dae778649e51 | 0.006700 |
| Own-site page, firm 5 | `firecrawl.web-scrape` | 2af3f4ae-9260-4de0-9790-9a3fe1deae84 | 0.002500 |
| Own-site page, firm 4 | `firecrawl.web-scrape` | 4c00d729-fd32-4133-ba3c-13c017127694 | 0.002500 |
| News item opened, firm 5 | `firecrawl.web-scrape` | f0086f95-e21c-4f57-b321-7ffaf74d6945 | 0.002500 |
| Staff list, firm 1 | `leadmagic.employee-finder` | e3fa4ad7-6ff6-4629-bf73-92b32f93603b | 0.035000 |
| Staff list, firm 2 | `leadmagic.employee-finder` | 3a4e001e-cf11-4d05-854a-e1754118acc9 | 0.035000 |
| Staff list, firm 3 | `leadmagic.employee-finder` | 4cf31853-0b5c-4f5d-bb2f-dc1193285452 | 0.035000 |
| Staff list, firm 4 | `leadmagic.employee-finder` | ae7a95b1-d44a-4b80-bcbf-72cd86e6abe4 | 0.035000 |
| Staff list, firm 5 | `leadmagic.employee-finder` | dbc4be53-d688-44b2-abbd-d7c9b97ff4f3 | 0.035000 |
| Email lookup, firm 1 | `quickenrich.people-email-find` | e8b69101-9b39-4895-90be-075e4426ff7c | 0.006800 |
| Email lookup, firm 2 | `quickenrich.people-email-find` | 4d176a14-93da-4ebb-8f5d-b827b6c204a4 | 0.006800 |
| Email lookup, firm 4 (none found) | `quickenrich.people-email-find` | c97a7ace-52b3-4261-ab81-9e22b9d80bab | 0.006800 |
| Email lookup, firm 5, first person (none found) | `quickenrich.people-email-find` | 57d21333-ebf0-4f5f-979a-a8aa3d93b937 | 0.006800 |
| Title search, firm 3 | `hunter.domain-email-search-flex` | 3870f7ad-772f-4cb4-ae61-48c533c79a3e | 0.033500 |
| Email check, firm 1 | `millionverifier.people-email-verify` | 4dffa3f6-c7c1-4ea2-acd3-6ddf545da31c | 0.002500 |
| Email check, firm 2 | `millionverifier.people-email-verify` | 8aef4b3e-48fc-44aa-b6a4-6298d21b9ca7 | 0.002500 |
| Email check, firm 3 | `millionverifier.people-email-verify` | 51e8ebac-5eec-49b8-a20a-a8d47230e866 | 0.002500 |
| Second email lookup, firm 4 | `leadmagic.people-email-find` | 0f48f2a7-4b2f-45c3-8ff5-5ef67634b1e3 | 0.035000 |
| Email lookup, firm 5, second person | `quickenrich.people-email-find` | 179670f9-fefc-40f9-b460-7f53551533da | 0.006800 |
| Email check, firm 4 | `millionverifier.people-email-verify` | 49bdf9a3-4318-4980-8e15-f8ffccda7e08 | 0.002500 |
| Email check, firm 5 | `millionverifier.people-email-verify` | 16a81f5e-d3d3-42fe-8dcb-dfb8c17756b6 | 0.002500 |
| **Total** | | | **0.367400** |

Company names, people's names and email addresses are kept in the private run
results and are excluded from this public note.

## Limits

- Five UK companies with many sites and one run. News coverage of smaller or
  quieter companies is not measured.
- The search returns web pages, not a news feed. It depends on Google's own
  dates, so an item's date is read on the page before it counts.
- The role check with Exa was not needed and did not run.
- A verified address is deliverable today. It does not prove consent, current
  role or that a message will be read.

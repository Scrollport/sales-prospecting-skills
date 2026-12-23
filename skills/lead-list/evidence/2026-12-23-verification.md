# Find Leads 2.2.0 — live verification

23 December 2026. Verified for a 10-contact list built from one sentence:
decision-makers at matching firms, each with a work email checked the same day
and a reason the firm fits. Not Customer-proven, and not evidence that any
listed person needs, wants or can buy anything.

This version drops Findymail, an optional title search that is leaving
Scrollport. The route is otherwise the one verified on 14 October 2026.

## Brief

"UK architecture practices with 10 to 50 staff", the default titles for
professional firms (Managing Partner, Partner, Director or Owner), 10 contacts,
one per firm, no skip list. Quoted maximum $0.70. Run as a customer's agent
would, through one authorised Scrollport connection over MCP.

## Result

| Step | Result |
| --- | --- |
| Companies discovered | 100 in one search |
| Website check (free) | 37 websites checked |
| Fit | 11 firms checked with company data; all 11 fit |
| People | 11 staff lists; every one had a wanted title, so the paid title search never ran |
| Email | 11 lookups, one with nothing found; 10 checks |
| Ready | **10 of 10**: 9 `ok`, 1 `catch_all` |
| Settled cost | **$0.368500** for 44 paid calls across 4 providers, against a maximum of $0.70 |
| Time | About 4.5 minutes from the first paid call to the last |

Summary line: `10 of 10 ready · 9 verified · 1 catch-all · $0.37 · 5 min`.

## Checks

| Check | Result |
| --- | --- |
| Total spend within the quoted maximum | Pass: $0.368500 |
| Every row has a wanted title, an email on the firm's domain, a check dated today, a source and a why-it-matched line from company data | Pass. One address is on the firm's older domain, which still forwards to its current site |
| No firm whose website redirects to another firm | Pass |
| No Source URL is a search-results link | Pass |
| No firm twice; no paid run duplicated | Pass: 44 runs, 44 distinct run IDs |
| CSV has the 14 documented columns; summary counts match the rows | Pass |
| At most five firms worked on at once | Not followed: the agent sent ten company-data calls together. It bought nothing extra, as every firm fitted |

## Receipt

| Step | Tool | Run ID | USD |
| --- | --- | --- | ---: |
| Find companies | `hunter.discover` | 3ddadd88-0481-4f1d-86e3-27cd37f163b4 | 0.002500 |
| Company data, firm 1 | `hunter.companies-enrich` | aa8d0665-95cf-4434-a1af-a635477f6062 | 0.006700 |
| Company data, firm 2 | `hunter.companies-enrich` | 08f7f78e-0320-4b36-840e-4cf241ec4182 | 0.006700 |
| Company data, firm 3 | `hunter.companies-enrich` | 4186427e-7d1c-4987-a3e3-aad525a872c5 | 0.006700 |
| Company data, firm 4 | `hunter.companies-enrich` | 6f604584-1196-4c1f-bce4-3b3a30ec2c60 | 0.006700 |
| Company data, firm 5 | `hunter.companies-enrich` | 0d1e9732-a48f-4865-9d3c-a59fc87fab41 | 0.006700 |
| Company data, firm 6 | `hunter.companies-enrich` | 1f8a878b-9b74-456b-bf87-2612d1a89870 | 0.006700 |
| Company data, firm 7 | `hunter.companies-enrich` | 0b322ffb-d5d7-403b-bfaa-996f3517485b | 0.006700 |
| Company data, firm 8 | `hunter.companies-enrich` | c323d1dc-d007-4925-80ed-6e486661c15b | 0.006700 |
| Company data, firm 9 | `hunter.companies-enrich` | 538f9bc5-1b1f-418f-8f73-24d5aed73a31 | 0.006700 |
| Company data, firm 10 | `hunter.companies-enrich` | 65d4d2b0-4e2f-4c37-b3f4-25c88719be5a | 0.006700 |
| Staff list, firm 1 | `leadmagic.employee-finder` | e4cc9795-7267-4d19-9c6f-ce12fcca9bb1 | 0.017500 |
| Staff list, firm 2 | `leadmagic.employee-finder` | 49958b63-adee-476c-a805-77d228f9e3ae | 0.017500 |
| Staff list, firm 3 | `leadmagic.employee-finder` | ea3430c9-9f9e-496d-a55d-ce9753386d06 | 0.017500 |
| Staff list, firm 4 | `leadmagic.employee-finder` | 4bf5276d-c24f-4280-932a-249286bf63bd | 0.017500 |
| Staff list, firm 5 | `leadmagic.employee-finder` | a3ad90fe-00dc-4816-9c46-c4d6bc2fb3f0 | 0.017500 |
| Staff list, firm 6 | `leadmagic.employee-finder` | 0d13a2d2-e7ab-49ec-8ec9-2bf5e7ed09d9 | 0.017500 |
| Staff list, firm 7 | `leadmagic.employee-finder` | 38e1efc5-3fbf-40be-99bd-ee05a2633e0c | 0.017500 |
| Staff list, firm 8 | `leadmagic.employee-finder` | 60c30d45-163b-416d-9562-89416d4c9ecd | 0.017500 |
| Staff list, firm 9 | `leadmagic.employee-finder` | ec3c0db9-d767-465d-9ec3-cc136c9fbb1a | 0.017500 |
| Staff list, firm 10 | `leadmagic.employee-finder` | bbfbaee9-65b1-4d04-876e-51fb89331465 | 0.017500 |
| Company data, firm 11 | `hunter.companies-enrich` | b9fad5d4-2605-4f77-b1e6-ab8ab2d89bf8 | 0.006700 |
| Staff list, firm 11 | `leadmagic.employee-finder` | db746762-3766-44e4-9524-ae939da1fc67 | 0.017500 |
| Email lookup, firm 1 | `quickenrich.people-email-find` | c61787b4-3e9a-4a5e-8d4a-b7e482f86fea | 0.006800 |
| Email lookup, firm 2 (none found) | `quickenrich.people-email-find` | 327bbeb0-cd91-4c8b-b90e-fdc9bcc8326b | 0.006800 |
| Email lookup, firm 3 | `quickenrich.people-email-find` | 4f81e601-c37f-4744-991e-e7a9086561b9 | 0.006800 |
| Email lookup, firm 4 | `quickenrich.people-email-find` | a8507099-7cf4-4057-beee-68433a7dc42e | 0.006800 |
| Email lookup, firm 5 | `quickenrich.people-email-find` | 17ee9ca0-b8b5-40c6-811f-807699b25a0a | 0.006800 |
| Email lookup, firm 6 | `quickenrich.people-email-find` | 77e8a5c6-abf1-476c-b2d4-743f900698dc | 0.006800 |
| Email lookup, firm 7 | `quickenrich.people-email-find` | d9f6d09c-6259-4a2c-8cb3-daed24f0d451 | 0.006800 |
| Email lookup, firm 8 | `quickenrich.people-email-find` | be0e7b28-ed0e-4e0a-a558-dd91cc78e790 | 0.006800 |
| Email lookup, firm 9 | `quickenrich.people-email-find` | f9b8b3b6-3d52-4f40-b3ff-6324375c38a4 | 0.006800 |
| Email lookup, firm 10 | `quickenrich.people-email-find` | dd350b36-7bf0-430d-b9fb-1e190ab94290 | 0.006800 |
| Email lookup, firm 11 | `quickenrich.people-email-find` | f52a429b-5ac9-4d43-b9a3-efa88f0303b0 | 0.006800 |
| Email check, firm 1 | `millionverifier.people-email-verify` | c0754125-4789-4c05-bba1-d523bff4c006 | 0.002500 |
| Email check, firm 3 | `millionverifier.people-email-verify` | 89c609ed-fa13-4b75-a3b8-61aba7eb711a | 0.002500 |
| Email check, firm 4 | `millionverifier.people-email-verify` | 4f3561fa-feaf-4baf-90e8-8aae088891c6 | 0.002500 |
| Email check, firm 5 | `millionverifier.people-email-verify` | 93b0eb8b-9e2c-4fe1-9e64-e8b55ba9a455 | 0.002500 |
| Email check, firm 6 | `millionverifier.people-email-verify` | 7d125d8e-7101-41b1-b675-1cf64116e301 | 0.002500 |
| Email check, firm 7 | `millionverifier.people-email-verify` | 2232fc1b-7160-4843-be65-11753db7752a | 0.002500 |
| Email check, firm 8 | `millionverifier.people-email-verify` | 77a086af-be08-46e1-985c-0c9cf9bb08e5 | 0.002500 |
| Email check, firm 9 | `millionverifier.people-email-verify` | 8ccee5bf-a12d-485b-82ec-0f2b0c43be58 | 0.002500 |
| Email check, firm 10 (catch-all) | `millionverifier.people-email-verify` | 3a0e5535-dc85-4149-8bbd-9c7a7dd2b57f | 0.002500 |
| Email check, firm 11 | `millionverifier.people-email-verify` | 5719cf59-a238-4ee0-8aef-1be83fb8edf8 | 0.002500 |
| **Total** | | | **0.368500** |

Firms are numbered in the order they were checked. Company names, people's
names and email addresses are kept in the private run results and are excluded
from this public note.

## Limits

- One vertical, one region, one run and the smallest list size. The 25-contact
  default was last run on 14 October 2026.
- Every staff list had a match, so this run says nothing new about the title
  search or the second email lookup.
- A catch-all domain accepts any address, so that one contact is unproven.
- A verified address is deliverable today. It does not prove consent, current
  role or that a message will be read.

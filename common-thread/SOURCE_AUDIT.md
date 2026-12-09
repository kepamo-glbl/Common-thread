# Source access audit

Started November 8, 2026. This is an incomplete discovery log. No feed is enabled and no full-text analysis permission has been established. A discoverable RSS URL or publicly readable article is not sufficient permission for every planned use.

| Source | Discovery status | Next check |
| --- | --- | --- |
| AP | Not investigated | Official feed/API availability, conditions and permitted metadata use |
| Reuters | Official customer RSS documentation located; direct retrieval returned 503 | Verify applicable product/license and whether a suitable no-cost route exists |
| NPR | Rights/permissions search result located on member station WBUR; retrieved page omitted substantive content | Read current official NPR terms and verify feed endpoint and permitted uses |
| PBS | Official RSS index located; direct retrieval returned 403 | Review index and terms through ordinary permitted access; do not bypass restriction |
| ABC News | Not investigated | Official feed/API and terms |
| CBS News | Not investigated | Official feed/API and terms |
| NBC News | Not investigated | Official feed/API and terms |
| CNN | Not investigated | Official feed/API and terms |
| Fox News | Not investigated | Official feed/API and terms |
| MS NOW | Not investigated | Current official feed/API and terms |
| The New York Times | Not verified | Official RSS/API documentation and restrictions |
| The Washington Post | Not investigated | Official feed/API and terms |

## Pilot roster as of December 5, 2026

The pilot uses Fox News, CBS News, MS NOW, PBS, NBC News, NPR, Washington Examiner, Newsweek, and TIME after reviewing article access. The table above records the earlier discovery work. Feed and terms review for Washington Examiner, Newsweek, and TIME remains pending. Article availability is tracked separately in the V2 manifest.

## Located references

- [PBS official RSS index](https://www.pbs.org/newshour/about/pbs-news-rss-feeds): search surfaced the page; opening it returned 403. This does not establish that an individual feed is unavailable.
- [Reuters customer RSS technical notes](https://liaison.thomsonreuters.com/page/rss-feeds-tech-notes): search excerpt describes RSS delivery for clients with a Reuters Connect account; opening returned 503. This does not establish a free public feed or usable license.
- [NPR rights information carried by WBUR](https://www.wbur.org/npr/179881519/rights-and-permissions-information): search excerpt describes restricted personal/noncommercial feed use subject to NPR terms, but retrieved body was incomplete. Treat as a lead, not approval.

Before enabling a source, record exact official endpoint, successful fetch date/status, example metadata fields, attribution/link requirements, applicable terms URL and review date, refresh/rate limits, and separate decisions for metadata display, transient text analysis, evidence retention and model training. Mark unresolved uses explicitly. Do not silently replace an unavailable official feed with a third-party scraper.

# UK Public Data Samples by KG SERVICES

Fresh sample datasets of UK public-sector tenders (Find a Tender), newly incorporated UK companies (Companies House), and UK CQC care providers (Care Quality Commission), published by [KG SERVICES](https://kjgservices.co.uk).

All three files are plain UTF-8 CSV with a header row, ready to open in Excel, Google Sheets, Python, or any BI tool.

| File | Rows | Source | What it contains |
| --- | --- | --- | --- |
| [samples/uk-public-tenders-sample.csv](samples/uk-public-tenders-sample.csv) | 20 | Find a Tender (FTS) | Open UK public-sector tender notices with buyer, value, sector, CPV code, and deadline |
| [samples/uk-new-companies-sample.csv](samples/uk-new-companies-sample.csv) | 20 | Companies House public register | UK companies incorporated on 26 December 2026, with SIC codes, sector, and registered office |
| [samples/uk-cqc-care-homes-sample.csv](samples/uk-cqc-care-homes-sample.csv) | 20 | CQC care directory (Care Quality Commission) | UK care homes with latest overall rating, postcode, local authority, provider, Companies House number, beds, and phone |

## 1. UK public tenders sample

### Schema

| Column | Description |
| --- | --- |
| `title` | Tender title as published by the buyer |
| `buyer` | Contracting authority or public body |
| `value` | Estimated contract value, for example `GBP 500,000` (blank if not stated) |
| `sector` | Sector label derived from the CPV code |
| `cpv` | Common Procurement Vocabulary code |
| `deadline` | Submission deadline (`YYYY-MM-DD`) |
| `published` | Publication date (`YYYY-MM-DD`) |
| `url` | Link to the notice on Find a Tender |
| `source` | Source feed (`fts` = Find a Tender) |

### First 5 rows

| title | buyer | value | sector | deadline | published |
| --- | --- | --- | --- | --- | --- |
| Morden Parade Restoration | London Borough of Merton | GBP 500,000 | Architecture and engineering | 2027-01-14 | 2026-12-24 |
| Term Contract for the Supply of Nuclear Extract | University of Dundee | GBP 300,000 | Laboratory and measuring equipment | 2027-01-25 | 2026-12-23 |
| Radiological Habits Study (2027 -2031) | Scottish Environment Protection Agency | GBP 584,000 | Environmental and cleaning services | 2027-02-02 | 2026-12-23 |
| Provision of British Sign Language Services | Scottish Police Authority |  | Business services | 2027-02-04 | 2026-12-22 |
| RCH703 - Human Resource Management & Payroll Solution | River Clyde Homes |  | Software packages | 2027-01-22 | 2026-12-22 |

## 2. UK new companies sample

### Schema

| Column | Description |
| --- | --- |
| `company_number` | Companies House company number |
| `company_name` | Registered company name |
| `company_type` | Company type, for example `Private limited company` |
| `sic_codes` | SIC 2007 codes, separated by semicolons |
| `sector` | SIC descriptions matching the SIC codes |
| `locality` | Registered office town or city |
| `registered_office` | Full registered office address |
| `incorporation_date` | Date of incorporation |
| `companies_house_url` | Link to the company record on Companies House |

### First 5 rows

| company_number | company_name | sector | locality | incorporation_date |
| --- | --- | --- | --- | --- |
| 17653881 | OMIRIX LIMITED | Business and domestic software development | Bury St. Edmunds | 26 December 2026 |
| 17653899 | DOOR AND DRIVE LOGISTICS LTD | Removal services; Other transportation support activities | Welwyn Garden City | 26 December 2026 |
| 17653883 | CROWN & NEEDLE TAILORS LTD | Other service activities n.e.c. | Luton | 26 December 2026 |
| 17653897 | AEROHEAT SOLUTIONS LTD | Plumbing, heat and air-conditioning installation | London | 26 December 2026 |
| 17653889 | BATUTRADES LTD | Retail sale via mail order houses or via Internet | Kettering | 26 December 2026 |

## 3. UK CQC care providers sample

UK care homes registered with the Care Quality Commission (CQC), taken from the official CQC care directory published on 23 December 2026. Useful for UK healthcare recruitment agencies, care home software and medical suppliers, and CQC compliance consultancies. Product page: [UK CQC Care Provider Leads](https://kjgservices.co.uk/uk-care-homes).

### Schema

| Column | Description |
| --- | --- |
| `name` | Care home name as registered with CQC |
| `overall_rating` | Latest CQC overall rating, for example `Good`, `Requires improvement`, or `Inadequate` |
| `postcode` | Care home postcode |
| `local_authority` | Local authority responsible for the area |
| `provider_name` | Registered provider that runs the care home |
| `companies_house_number` | Provider Companies House number, where CQC holds one (blank for councils, charities, and individuals) |
| `beds` | Number of registered care home beds |
| `phone` | Care home telephone number |
| `cqc_url` | Link to the location on the CQC website |

### First 5 rows

| name | overall_rating | postcode | local_authority | provider_name | beds |
| --- | --- | --- | --- | --- | --- |
| Springfield Lodge | Good | LA4 6AP | Lancashire | Morecambe Care Limited | 15 |
| Park View Care Home | Requires improvement | L8 3SR | Liverpool | Park View Care Home (Liverpool) Limited | 56 |
| Spring House | Requires improvement | EX2 4PD | Devon | Elysium Healthcare No. 4 Limited | 6 |
| GHC Nursing Home | Good | NG16 2GE | Nottinghamshire | Giltbrook Health Care Limited | 40 |
| Ivy Lodge Retirement Home | Good | YO32 3YP | York | Ivy Lodge Care Limited | 33 |

## Python quickstart

Fetch the latest UK public tenders from the KG SERVICES REST API. No API key is required. Uses only the Python standard library.

```python
import json
import urllib.parse
import urllib.request

params = urllib.parse.urlencode({"source": "fts", "stage": "tender", "limit": 20})
url = "https://api.kjgservices.co.uk/v1/uk-tenders?" + params

request = urllib.request.Request(url, headers={"Accept": "application/json", "User-Agent": "kg-services-samples"})
with urllib.request.urlopen(request, timeout=30) as response:
    data = json.load(response)

for tender in data["tenders"]:
    print(tender["publishedDate"][:10], "|", tender["buyerName"], "|", tender["title"])
```

Add `keyword` or `cpv` to narrow the results, for example `keyword=construction`. Full endpoint reference: [api.kjgservices.co.uk/openapi.json](https://api.kjgservices.co.uk/openapi.json).

## Get the full, daily-updated data

- [Live Portal and Custom Feeds](https://kjgservices.co.uk): browse all KG SERVICES feeds and request custom data
- [UK CQC Care Provider Leads](https://kjgservices.co.uk/uk-care-homes): care home leads with ratings, bed counts, and Companies House links
- [Daily Radar Alerts](https://radar.kjgservices.co.uk): KG Radar Pro at £29/mo or Agency at £79/mo, with saved watchlists and CSV/JSON export
- [REST API Docs](https://api.kjgservices.co.uk): zero-key REST API for UK and EU public data
- [Apify Store](https://apify.com/kg-services): scheduled monitors and exports
- [RapidAPI](https://rapidapi.com/kgservices/api/kg-services-eu-uk-tenders-and-clinical-trials1): hosted API plans
- [Zyla API Hub](https://zylalabs.com/api-marketplace/other/uk+and+eu+public+data+api/17746): UK and EU Public Data API
- Contact: [hello@kjgservices.co.uk](mailto:hello@kjgservices.co.uk)

## Licence and attribution

Tender data is sourced from Find a Tender, published by the UK Cabinet Office. Company data is sourced from the Companies House public register. Care provider data contains public sector information from the Care Quality Commission. All are public-sector information published under the Open Government Licence v3.0.

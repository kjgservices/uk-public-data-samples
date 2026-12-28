# UK Public Data Samples by KG SERVICES

Fresh sample datasets of UK public-sector tenders (Find a Tender), newly incorporated UK companies (Companies House), UK CQC care providers (Care Quality Commission), UK council planning applications (via PlanIt), and currently recruiting UK clinical trials (ClinicalTrials.gov), published by [KG SERVICES](https://kjgservices.co.uk).

All five files are plain UTF-8 CSV with a header row, ready to open in Excel, Google Sheets, Python, or any BI tool.

| File | Rows | Source | What it contains |
| --- | --- | --- | --- |
| [samples/uk-public-tenders-sample.csv](samples/uk-public-tenders-sample.csv) | 20 | Find a Tender (FTS) | Open UK public-sector tender notices with buyer, value, sector, CPV code, and deadline |
| [samples/uk-new-companies-sample.csv](samples/uk-new-companies-sample.csv) | 20 | Companies House public register | UK companies incorporated on 26 December 2026, with SIC codes, sector, and registered office |
| [samples/uk-cqc-care-homes-sample.csv](samples/uk-cqc-care-homes-sample.csv) | 20 | CQC care directory (Care Quality Commission) | UK care homes with latest overall rating, postcode, local authority, provider, Companies House number, beds, and phone |
| [samples/uk-planning-applications-sample.csv](samples/uk-planning-applications-sample.csv) | 20 | UK council planning registers (via PlanIt) | Recent planning applications from Leeds, Manchester, and Bristol with site address, postcode, description, application type, status, dates, and inferred trades |
| [samples/clinical-trials-sample.csv](samples/clinical-trials-sample.csv) | 20 | ClinicalTrials.gov | Currently recruiting clinical trials with a UK study site, with sponsor, phase, condition, status, UK locations, and start date |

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

## 4. UK planning applications sample

Recent UK council planning applications from Leeds, Manchester, and Bristol, collected on 28 December 2026 with the KG SERVICES UK Planning Applications Monitor. Useful for UK architects, construction firms, solar and EV installers, property developers, and commercial fit-out suppliers looking for new project leads. Product page: [UK Planning Applications](https://kjgservices.co.uk/uk-planning-applications).

Records cover the site and the proposal only. Applicant names, personal emails, and phone numbers are not included.

### Schema

| Column | Description |
| --- | --- |
| `authority` | Council or planning authority handling the application |
| `reference` | Council planning application reference |
| `site_address` | Address of the application site |
| `postcode` | Site postcode, where published |
| `description` | Description of the proposed works |
| `application_type` | Application type as published by the council, for example `Full Planning Application` |
| `status` | Decision state, for example `Undecided` or `Permitted` |
| `start_date` | Date the application appeared on the register (`YYYY-MM-DD`) |
| `received_date` | Date the council received the application |
| `validated_date` | Date the council validated the application |
| `decided_date` | Decision date (blank while undecided) |
| `agent_company` | Agent company name, where published (blank if none) |
| `inferred_trades` | Trades suggested by the description, separated by semicolons, for example `roofing; solar and EV` |
| `council_url` | Link to the application on the council planning portal |
| `planit_url` | Link to the application record on PlanIt |

### First 5 rows

| authority | reference | site address | description | application type | status | start date |
| --- | --- | --- | --- | --- | --- | --- |
| Leeds | 26/07103/FU | 21 School Lane Collingham Wetherby LS22 5BQ | Addition of six solar panels to the front roof slope | Full Planning Application | Undecided | 2026-12-23 |
| Leeds | 26/07040/DPD | 1 Back Lane Guiseley Leeds LS20 8DS | Determination for the installation of solar equipment on domestic premises | Permitted Development Determination | Undecided | 2026-12-24 |
| Leeds | 26/07141/CLP | Hickory's Smokehouse Adel Otley Road Adel Leeds LS16 7PH | Certificate of Proposed Lawful Development for the installation of two electric vehicle... | Certificate of Proposed Lawful Use | Undecided | 2026-12-21 |
| Leeds | 26/07151/FU | 141 Street Lane Roundhay Leeds LS8 1AA | Glazed canopy to shop front | Full Planning Application | Undecided | 2026-12-22 |
| Leeds | 26/06900/FU | 2 Raynville Road Bramley Leeds LS12 2TF | Change of use from Funeral Directors to mixed use consisting of a dwelling and retail... | Full Planning Application | Undecided | 2026-12-23 |

## 5. Clinical trials leads sample

Clinical trials that are currently recruiting and have at least one study site in the United Kingdom, taken from the public ClinicalTrials.gov register on 28 December 2026. Useful for UK contract research organisations, clinical trial sites, life sciences recruitment agencies, laboratory equipment suppliers, and regulatory or quality consultancies looking for active studies and sponsors. Product page: [Clinical Trials Leads](https://kjgservices.co.uk/clinical-trials).

### Schema

| Column | Description |
| --- | --- |
| `nct_id` | ClinicalTrials.gov study identifier, for example `NCT07761117` |
| `title` | Study title as registered |
| `sponsor` | Lead sponsor running the study |
| `phase` | Trial phase, for example `Phase 2` or `Phase 1/2` (`Not applicable` where no phase applies) |
| `condition` | Condition or conditions studied, separated by semicolons |
| `status` | Recruitment status (`Recruiting` for every row in this sample) |
| `location` | UK towns and cities with a study site, separated by semicolons, followed by the country |
| `start_date` | Study start date (`YYYY-MM-DD`, or `YYYY-MM` where only the month is registered) |

### First 5 rows

| nct id | title | sponsor | phase | condition | location | start date |
| --- | --- | --- | --- | --- | --- | --- |
| NCT07761117 | A Study to Investigate CV Outcomes With Elecoglipron Compared With Placebo in Adult Participants With HFpEF or HFmrEF | AstraZeneca | Phase 3 | Heart Failure With Preserved Ejection Fraction (HFpEF); Heart Failure With Mildly Reduced Ejection Fraction (HFmrEF) | Ashton-under-Lyne; Basildon; Belfast; Birmingham; Brighton; Bristol; Cardiff; Clydebank; Dundee; Glasgow; Kings Lynn; Leeds; London; Sandbach; Southampton; Woodbridge, United Kingdom | 2026-08-24 |
| NCT06662890 | Heart Attack Blood Oxygen Therapy Trial | NHS National Waiting Times Centre Board | Not applicable | Myocardial Infarct; Remodeling, Left Ventricle | Clydebank, United Kingdom | 2024-10-25 |
| NCT07219459 | Visugromab, Nivolumab and Lenvatinib Compared to Double Placebo and Lenvatinib in Unresectable or Metastatic Hepatocellular Carcinoma Post Anti-PD-(L)1 Failure | CatalYm GmbH | Phase 2 | Unresectable or Metastatic Hepatocellular Carcinoma; Child-Pugh A Hepatocellular Carcinoma; Failure of First-Line Treatment That Included an Approved Anti PD-(L)1 Compound | Edinburgh; London; Manchester, United Kingdom | 2026-03-19 |
| NCT04811560 | A Phase 1/2 Study of Bleximenib in Participants With Acute Leukemia (cAMeLot-1) | Janssen Research & Development, LLC | Phase 1/2 | Acute Leukemia; Primary Myelofibrosis; Essential Thrombocythemia | Cardiff; Leeds; Liverpool; London; Manchester; Oxford; Plymouth, United Kingdom | 2021-05-19 |
| NCT07002320 | Investigating SX-682 in Combination With Apalutamide in Metastatic Castration-resistant Prostate Cancer | Institute of Cancer Research, United Kingdom | Phase 1/2 | Metastatic Castrate-Resistant Prostate Cancer (mCRPC) | Belfast; Cambridge; Sutton, United Kingdom | 2025-04-28 |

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
- [UK Planning Applications](https://kjgservices.co.uk/uk-planning-applications): council planning applications tagged by trade for architects, builders, and installers
- [Clinical Trials Leads](https://kjgservices.co.uk/clinical-trials): recruiting UK and EU clinical trials with sponsors, phases, and study locations
- [Daily Radar Alerts](https://radar.kjgservices.co.uk): KG Radar Pro at £29/mo or Agency at £79/mo, with saved watchlists and CSV/JSON export
- [REST API Docs](https://api.kjgservices.co.uk): zero-key REST API for UK and EU public data
- [Apify Store](https://apify.com/kg-services): scheduled monitors and exports
- [RapidAPI](https://rapidapi.com/kgservices/api/kg-services-eu-uk-tenders-and-clinical-trials1): hosted API plans
- [Zyla API Hub](https://zylalabs.com/api-marketplace/other/uk+and+eu+public+data+api/17746): UK and EU Public Data API
- Contact: [hello@kjgservices.co.uk](mailto:hello@kjgservices.co.uk)

## Licence and attribution

Tender data is sourced from Find a Tender, published by the UK Cabinet Office. Company data is sourced from the Companies House public register. Care provider data contains public sector information from the Care Quality Commission. Planning application data is sourced from UK council planning registers via PlanIt and remains subject to the terms of the originating councils. Tender, company, care provider, and planning application data are public-sector information published under the Open Government Licence v3.0. Clinical trial data is sourced from ClinicalTrials.gov, maintained by the US National Library of Medicine.

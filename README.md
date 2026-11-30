# How to Scrape Prace.cz: Czech Job Postings with Salary in CZK, Remote Work, Contract and Apply Link (Prace.cz API)

> **Run it now, no code: [prace-jobs-scraper on the Apify Store](https://apify.com/bibian/prace-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job posting ($1.20 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Prace.cz scraper: Czech job offers with company, city, salary in CZK, remote work, contract, working time, apply link and dates. No login. JSON, CSV, Excel. [Prace.cz](https://www.prace.cz) is one of the main Czech job boards: about 17,000 live offers on 29 Nov 2026, from Prague and Brno to every small town. No login and no proxy to configure: the pre-filled run returns 50 offers with their full text in under a minute.

Searches this page answers: Prace.cz scraper, prace.cz API, Czech job postings dataset, jobs in Prague and Brno, Czech salaries in CZK, work from home jobs Czech Republic, brigáda, how to scrape Prace.cz, monitor new Czech jobs daily.

## What you get from the Prace.cz scraper

- **What you get.** Job offers from all of Czechia: title, employer, town, quarter and region, the salary when the employer published one (in CZK, range and period), the remote-work type, working time, contract kinds, education, languages, benefits, publication and expiry dates, the apply link and the full text.
- **Speed.** 50 offers with full details in 35 to 45 seconds. Without details, 100 offers take about 10 seconds: a result page carries 40 offers.
- **Try it.** Click **Try for free**: the form is already filled with a search for drivers in Prague and 50 offers. Clear the search URL and the run reads the offers of the last 7 days.
- **Filters.** Keywords, place and distance, working time, contract type, work from home, published within, minimum salary, advertiser, who the offer suits, education, language. Or paste any search URL copied from the site.
- **Keep it fresh.** Schedule it daily with **Published within** and **Only new results**: each run returns only the offers earlier runs did not deliver.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 30 November 2026, long texts shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

One record per offer. The unified job fields (the same names as our other job scrapers, following schema.org `JobPosting`) come first; the prace.cz fields come after them.

Real rows from a run with the pre-filled input on 29 Nov 2026:

| Job | Company | Town | Remote | Salary (CZK) | Posted |
|---|---|---|---|---|---|
| SALES MANAGER \| Kariérní růst na Head of Sales | Projects 4GASTRONOMY s.r.o. | Praha | hybrid | 40,000-60,000 per month | 2026-11-27 |
| Kurýr/řidič pro Bolt food nebo taxi až 3.500kč/den | FH - partner s.r.o. | Praha | onsite | 200-380 per hour | 2026-11-29 |
| Skladník - řidič VZV (m/ž) *SEZÓNNÍ BONUS* | DATART | Praha | onsite | 40,000-53,000 per month | 2026-11-20 |

The third row is an offer that opens on the employer's own careers site: the result page gives its title, employer, town, salary, remote type and dates, and nothing else (see Limits and honest notes).

One record, abridged:

```json
{
  "id": "prace.cz:2df1871b-663a-47ac-82fb-2e1a49021733",
  "url": "https://www.prace.cz/nabidka/2df1871b-663a-47ac-82fb-2e1a49021733/",
  "title": "SALES MANAGER | Kariérní růst na Head of Sales",
  "companyName": "Projects 4GASTRONOMY s.r.o.",
  "confidentialCompany": false,
  "companyUrl": null,
  "locationLabel": "Praha-Holešovice",
  "city": "Praha",
  "region": "Hlavní město Praha",
  "postalCode": "17000",
  "country": "CZ",
  "remote": "hybrid",
  "employmentType": "full_time",
  "salaryMin": 40000,
  "salaryMax": 60000,
  "salaryCurrency": "CZK",
  "salaryPeriod": "month",
  "datePosted": "2026-11-27T09:28:51+01:00",
  "validThrough": "2026-12-28T23:59:59+01:00",
  "experienceLevel": "absolventi, lidé bez praxe",
  "industry": "Prodej a obchod, Stavebnictví a reality",
  "skills": [],
  "source": "prace.cz",
  "sourceId": "2df1871b-663a-47ac-82fb-2e1a49021733",
  "scrapedAt": "2026-11-29T06:48:10.666Z",
  "applyUrl": "https://www.prace.cz/odpovedni-formular/2df1871b-663a-47ac-82fb-2e1a49021733/",
  "adId": "2001557037",
  "district": "Holešovice",
  "otherWorkplaces": 0,
  "workTime": "práce na plný úvazek",
  "contractKinds": ["pracovní smlouva"],
  "contractTypes": ["employment_contract"],
  "education": "středoškolské s maturitou nebo vyšší odborné",
  "languages": ["angličtina (středně pokročilá)"],
  "suitableFor": ["absolventi", "lidé bez praxe"],
  "professions": ["Account Manager", "Business Development Manager", "Key Account Manager", "Obchodní referent", "Obchodní ředitel/manažer", "Obchodní zástupce"],
  "benefits": ["Bonusy/prémie", "Flexibilní začátek/konec pracovní doby", "Stravenky/příspěvek na stravování", "Možnost občasné práce z domova"],
  "employerType": "employer",
  "offerLanguage": "cs",
  "updatedAt": "2026-11-27T09:46:52+00:00",
  "isPromoted": false,
  "hasCareersSite": false,
  "externalUrl": null,
  "companyId": "01fa8b",
  "searchUrl": "https://www.prace.cz/nabidky/praha/?q=%C5%99idi%C4%8D",
  "description": "Vaše zkušenosti. Vaše ambice. Váš prostor něco vybudovat\n\nMáte zkušenosti s B2B obchodem, baví Vás budovat vztahy ..."
}
```

How the fields are filled:

- `id` is `prace.cz:<the offer's identifier on the site>` and `url` the public offer address. `adId` is the offer's numeric number. `applyUrl` is where a candidate applies: the offer's reply form on prace.cz (the actor never opens it) or, for an offer on an employer's careers site, that address.
- `title`, `companyName`, `locationLabel`, the salary, the remote type, the working-time types, the dates, the fields and professions come from the result page; everything marked "details" below comes from the offer's own page and is `null` (or an empty list) without it.
- `city` is the town, `district` the quarter after the hyphen (`Praha-Holešovice`), `otherWorkplaces` how many more workplaces the offer lists (an offer for several towns is filed under the first). `region` is the region (kraj) from the site's own town index, `null` when an offer is open everywhere or for several regions. `postalCode` (details) is filled only for an offer with one workplace.
- `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` are the figures the **employer chose to show**, in numbers: a range, or a single amount in both fields; `salaryPeriod` is `month`, `day` or `hour` as published. When the site shows "Plat neuveden" (salary not stated) the four fields are `null`, even if the site's own data holds a figure. Nothing is estimated. About half of the offers show one.
- `remote` is `onsite`, `hybrid` (partly from home) or `remote` (fully remote), from the site's own work-location type.
- `employmentType` is `full_time`, `part_time`, `temporary` (side jobs and seasonal work) or `internship`, from the site's working-time types (an offer open to full and part time reads `full_time`). `workTime`, `contractKinds` and `education` (details) keep the site's own wording, and `contractTypes` (details) reads the contract kinds as `employment_contract`, `self_employed`, `agreement` or `other`, the values of the **Contract type** filter; `employerType` (details) says `employer`, `agency` or `nonprofit`.
- `datePosted` and `validThrough` are the publication date and the end of the publication, as ISO 8601 with the Prague offset; `updatedAt` is the site's last-update time.
- `experienceLevel` is the site's "suitable also for" line (`lidé bez praxe`, `absolventi`): prace.cz has no seniority field, so it is `null` when the employer ticked nothing.
- `languages`, `benefits` (details) are the lines of the offer page; `professions` and `industry` are the trades and fields the site files the offer under.
- `hasCareersSite` is `true` when the offer opens on the employer's own careers site (`externalUrl` is that address without tracking parameters). `companyUrl` is the employer's profile on prace.cz (details, when it has one), `companyId` the employer's code on the site. `searchUrl` is added when the offer came from a pasted URL.
- `companyName` is `null` and `confidentialCompany` is `true` when the employer is hidden or named like a private person.

## Use cases

- **Watch Czech salaries**: `salaryMin`, `salaryMax`, `salaryCurrency` and `salaryPeriod` hold the range the employer published, in numbers (per month, day or hour), so a pay report by trade, town or region is one group-by.
- **Track remote and hybrid work**: every row says `onsite`, `hybrid` or `remote`, from the site's own work-location type, and the site's remote filter is an input.
- **Feed a job alert or an aggregator**: a stable `id`, the publication and expiry dates, the apply link and the employer on every row.
- **Follow one employer or one trade**: company name, the employer's code on the site, fields and professions as the site files them, region, town and quarter.
- **Paste a search URL**: run a search on prace.cz (a keyword, a town, a region, filters), copy the address bar into **Search URLs** and get exactly what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search result pages of prace.cz (`prace.cz/nabidky/...`: towns, regions and theme pages included; the search form's `/hledat/` address is read from the same list under `/nabidky/`). Their filters are applied as typed on the site; the page parameter is ignored. |
| `keywords` | A job title or skill (`programátor`, `účetní`, `řidič`). Several separated by commas are searched together: an offer matching any of them is returned. |
| `location` | A town (`Praha`, `Brno`, `České Budějovice`) or a region (`Jihomoravský kraj`), several separated by commas (one search each). Empty means all of Czechia. A name the site does not know is skipped with a warning. |
| `radiusKm` | The place itself (what the site lists for the town), or +10 to +50 km around each town of **Location**. |
| `workTime` | Any, full time, part time, side jobs (brigáda), or internships and trainee programmes. |
| `contractType` | Any, employment contract, self-employed (živnostenský list / IČO) or agreement (DPP / DPČ). |
| `homeOffice` | Any, hybrid or fully remote, or fully remote only. |
| `publishedWithin` | Any time, last 24 hours, 3 days or a week. |
| `minSalary` | The site's own salary filter, gross monthly amount. The site also matches some offers whose amount it keeps hidden: those rows have empty salary fields. |
| `employerType` | Any, direct employer or recruitment agency. |
| `suitableFor` | Any, people without experience, graduates, students, retired people, people on parental leave, people with a disability, refugees from Ukraine. |
| `education` | Any, elementary school, apprenticeship, school-leaving exam (maturita) or university. |
| `language` | Any, or the language the offer asks for: Czech, English, German, French, Russian, Polish, Italian, Spanish. |
| `includeCareerSiteOffers` | On by default. Off keeps only the offers that have a full page on prace.cz. |
| `maxItems` | The run stops once this many offers are saved (default 50). The site serves the first 10,000 offers of a search. |
| `onlyNew` | For scheduled runs: skips what an earlier run of the same search already delivered, without opening those offers. |
| `includeDescriptions` | Adds the full text, working time, contract kinds, education, languages, benefits and the employer's page. Opens one page per offer. Off, the run reads the result pages only. |

The fields make a search of their own when you fill them in; they do not narrow a pasted URL. Leave everything empty to read the offers of the last 7 days.

Ready-to-copy inputs. The searches below were run on the Apify cloud on 30 November 2026 with `maxItems` at 5 or 10 and nothing else changed. Each costs the start fee of $0.0025 (one start event, 1 GB) plus $0.0012 per posting at the free-plan price.

The Actor's pre-filled search (drivers in Prague, from a pasted Prace.cz search address), cut to 5 postings. It ran in 6.5 seconds. Three of the five open on the employer's own careers site, so only two come with the full text (see the notes below). Cost of the 5 postings: $0.0085.

```json
{
  "searchUrls": [
    "https://www.prace.cz/nabidky/praha/?q=%C5%99idi%C4%8D"
  ],
  "maxItems": 5
}
```

Postings that mention `programátor` (programmer) in Prague and offer hybrid or fully remote work, with no date filter. The 10 test rows came from 6 employers, 5 are `remote` and 5 `hybrid`, 8 carry the full text and 2 state a salary. It ran in 12 seconds. Cost of the 10 postings: $0.0145.

```json
{
  "keywords": "programátor",
  "location": "Praha",
  "homeOffice": "hybrid_or_remote",
  "maxItems": 10
}
```

A fast listing of full-time postings in Brno, without the full text: the result pages only. The 10 test rows took 4 seconds; 9 of them state a salary. Three rows have no town: they are open in several regions or in all of Czechia (`locationLabel` says so), and the Actor does not invent a town for them. Cost of the 10 postings: $0.0145.

```json
{
  "location": "Brno",
  "workTime": "full_time",
  "includeDescriptions": false,
  "maxItems": 10
}
```

For a daily watch (not run as such in the tests above, because "only new" keeps a memory in your account): the postings of the last 24 hours, delivered and billed once.

```json
{
  "publishedWithin": "24h",
  "onlyNew": true,
  "maxItems": 500
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/prace-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with a working search.
2. Change the keywords, the place, the filters or paste a Prace.cz search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily alert, open **Schedules**, create a daily schedule for the Actor with **Only new results** ticked, and optionally add an integration that sends new results to Slack, e-mail or Google Sheets.

### 2. Apify API with JavaScript

```bash
npm install apify-client
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
import { ApifyClient } from 'apify-client';

const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const client = new ApifyClient({ token });

// maxItems is kept at 5 so this test stays quick and cheap: raise it for a real export.
const input = {
    searchUrls: [
        'https://www.prace.cz/nabidky/praha/?q=%C5%99idi%C4%8D'
    ],
    maxItems: 5
};

// 1024 MB is enough for this Actor and keeps the start fee low (one start event per GB).
const run = await client.actor('bibian/prace-jobs-scraper').call(input, { memory: 1024 });
const { items } = await client.dataset(run.defaultDatasetId).listItems({ clean: true });

console.log(`${items.length} job postings`);
for (const job of items) {
    const range = job.salaryMax && job.salaryMax !== job.salaryMin ? `${job.salaryMin}-${job.salaryMax}` : `${job.salaryMin ?? job.salaryMax}`;
    const pay = job.salaryMin || job.salaryMax ? `${range} ${job.salaryCurrency}/${job.salaryPeriod}` : 'salary not stated';
    console.log(`${job.title} | ${job.companyName ?? 'confidential'} | ${job.city ?? job.locationLabel} | ${job.remote} | ${pay}`);
}
```

The complete file is [`examples/run.js`](examples/run.js) (ES module, Node 18 or later).

### 3. Apify API with Python

```bash
pip install apify-client
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
import os
import sys

from apify_client import ApifyClient

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

# Job titles can hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

client = ApifyClient(token)

# maxItems is kept at 5 so this test stays quick and cheap: raise it for a real export.
run_input = {
    "searchUrls": [
        "https://www.prace.cz/nabidky/praha/?q=%C5%99idi%C4%8D"
    ],
    "maxItems": 5
}

# 1024 MB is enough for this Actor and keeps the start fee low (one start event per GB).
run = client.actor("bibian/prace-jobs-scraper").call(run_input=run_input, memory_mbytes=1024)
if run is None:
    sys.exit("The run did not start.")

count = 0
for job in client.dataset(run.default_dataset_id).iterate_items(clean=True):
    count += 1
    low, high = job.get("salaryMin"), job.get("salaryMax")
    if low or high:
        span = f"{low}-{high}" if high and high != low else f"{low or high}"
        pay = f"{span} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = "salary not stated"
    print(f"{job['title']} | {job.get('companyName') or 'confidential'} | {job.get('city') or job.get('locationLabel')} | {job.get('remote')} | {pay}")
print(f"{count} job postings")
```

The complete file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because the postings hold characters its default code page cannot print.

## Pricing

Pay per result: **$0.0012 per job posting** ($1.20 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; paid Apify plans get lower ones (down to $0.00096 per posting, $0.96 per 1,000, on the highest tiers). A run that saves 100 postings costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, because the test runs of the inputs above peaked at 77 MB. For an export of several thousand postings in one run, raise `memory`. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (30 November 2026); the [Store page](https://apify.com/bibian/prace-jobs-scraper) is the reference.

## Limits and honest notes

- **The pre-filled test shows the careers-site effect.** 3 of the 5 sample rows open on the employer's own careers site and keep only the result page's data (`hasCareersSite: true`, no full text, see below). Switch **Include offers on employers' career sites** off to leave them out.
- **Not every posting shows a salary.** 4 of the 5 sample rows state one, 2 of the 10 rows of the remote search. The Actor writes only a figure the employer chose to show; "Plat neuveden" (salary not stated) stays `null`.
- **Czech words match best.** `programátor` and `programmer` give different postings, as on the site.
- The site serves at most 250 result pages of 40 offers, so 10,000 offers per search. For a larger pull, split the search by town, by region or by publication window, or add several search URLs.
- A run with details opens one page per offer at one request per second: 50 offers take under a minute, 500 about seven minutes. Without details the same 500 take about 15 seconds. With details a run makes about one request per result (the site sends some offer pages on to the employer's profile page, which counts as a second request), and about 0.1 without.
- Offers on an employer's own careers site (one in four to four in ten depending on the search) have no offer page to read: their rows carry the result page's data only, with `hasCareersSite: true`.
- Prague is its own region. For other towns the region comes from the town index of the site; an offer open everywhere in Czechia (`locationLabel: "Česko"`) or in several regions has `city` and `region` empty.
- The result lists put promoted offers first and are not strictly sorted by date. **Only new results** therefore reads every page of the search (up to 250 requests) but opens only the offers it has not delivered before. Its `maxItems` counts new offers only.
- Titles and descriptions are the employers' own text, mostly Czech, some Slovak or English, with no translation.
- Jobs abroad (`prace.cz/nabidky/zahranici/`) are listed by country; a place that is not a country there has `country: null` unless the offer page states one.
- Search URLs accept result pages (`prace.cz/nabidky/...` and the form's `prace.cz/hledat/...`). A single offer, a company page, a careers-site address, `jobs.cz` or an account page is refused with a message.
- An offer that disappears between the result page and its own page is skipped, with a warning in the log.
- The dataset contains job offers only. No candidate or recruiter personal data is collected.
- This is an unofficial tool, not affiliated with Prace.cz. Check the rules that apply to your use of the data, for example data protection law.

## FAQ

**Do I need an account, cookies or a proxy for prace.cz?** No. The actor reads publicly visible pages only, and a plain request reaches them.

**Why is a keyword search with several words broad?** Several keywords separated by commas are searched together, as the site does: an offer matching any of them is returned. Use one keyword, or a theme page URL, for a tighter list.

**Why do some offers have no full text, contract or apply form?** Between one offer in four and four in ten, depending on the search (mostly large employers), open on the employer's own careers site, which has no data a plain request can read. They keep the result page's data: title, employer, town, region, salary, remote type, dates and the careers-site address as `applyUrl`. Switch **Include offers on employers' career sites** off to leave them out.

**Why is a salary empty when the site's salary filter matched the offer?** The site filters on the amount the employer gave it, shown or not. The actor writes only what the offer page shows.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML table or RSS, from the dataset page or through the API.

**Is it legal to scrape?** The actor collects publicly visible offers and keeps to one request per second. How you use the data is your responsibility: check the site's terms and the laws that apply to you, for example the GDPR.

**Need another site, a missing field or a new filter?** Open an issue in the Issues tab and say what you need, with an example URL if you have one.

## Related Actors

- [Jobs.cz Scraper · Czech Jobs & Salaries](https://apify.com/bibian/jobs-cz-jobs-scraper): the other large Czech board.
- [Profesia.sk Scraper · Slovak Jobs & Salaries](https://apify.com/bibian/profesia-jobs-scraper): Slovak job postings.
- [InfoPraca Scraper · Poland Jobs & Salaries](https://apify.com/bibian/infopraca-jobs-scraper): Polish job postings.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.

The code in `examples/` is released under the MIT license (see [LICENSE](LICENSE)). The data belongs to its original publishers.

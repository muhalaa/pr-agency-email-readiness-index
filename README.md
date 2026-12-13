# PR & Communications Agency Email Readiness Index, 2026-12b

The public email records (MX, SPF, DMARC, with DKIM, BIMI, MTA-STS and TLS-RPT reported) of 1,051 PR, communications and marketing-communications agency domains, read from DNS and graded A to F. One row per agency, plus totals by size, region and source.

- **Canonical page:** https://roimaxi.com/research/pr-agency-email-readiness-index
- **Publisher:** ROI Maximizer (https://roimaxi.com), a B2B lead generation agency that runs cold email for PR agencies among others (see Disclosure)
- **Edition:** 2026-12b. The first edition (2026-12, 621 agencies) covered three mostly American and global lists. This edition adds Sortlist's UK and European listings and re-reads every domain, old and new, on one day, so Europe is now the larger half of the index.
- **Source lists read:** 12 and 13 December 2026
- **Records read:** 13 December 2026
- **Licence:** CC BY 4.0 (see `LICENSE`)
- **Also on:** Hugging Face, https://huggingface.co/datasets/muhalaa/pr-agency-email-readiness-index ; Kaggle, https://www.kaggle.com/datasets/moealhosni/pr-agency-email-readiness-index-2026-12
- **Sister datasets:** the same checks on lead generation agencies (https://github.com/muhalaa/lead-generation-agency-email-readiness-index), US banks (https://github.com/muhalaa/us-bank-email-readiness-index), US credit unions (https://github.com/muhalaa/us-credit-union-email-readiness-index) and UK banks and building societies (https://github.com/muhalaa/uk-bank-email-readiness-index)

## What is in it

| File | Rows | What it is |
|---|---|---|
| `data/pr-agency-email-readiness-index.csv` | 1,051 | Every graded agency domain: agency name, domain, grade, HQ country and region, listed size, source, and each check's result. |
| `data/pr-agency-email-readiness-aggregates.csv` | 17 | Totals for all 1,051 domains, and by listed size, region and source. No agency is named. |

The data is about agencies and their public DNS records. It contains no personal data: no names of people, no email addresses, no contact details.

## Headline figures (records read 13 December 2026)

| Reading | All (1,051) | PRovoke Global Top 300 (171) | O'Dwyer's ranked U.S. firms (137) | Clutch PR category (393) | Sortlist UK and Europe (451) |
|---|---|---|---|---|---|
| Grade A | 29.9% | 50.9% | 40.9% | 31.3% | 20.4% |
| Grade A or B | 75.3% | 91.8% | 82.5% | 75.6% | 70.3% |
| Grade D or F | 21.8% | 5.8% | 15.3% | 21.1% | 26.8% |
| Enforcing DMARC (quarantine or reject) | 35.4% | 56.7% | 46.0% | 37.7% | 25.7% |
| DMARC p=none | 46.0% | 38.6% | 40.9% | 44.8% | 51.2% |
| No DMARC record | 18.5% | 4.7% | 12.4% | 17.6% | 22.8% |

By size: agencies with 1 to 9 employees enforce DMARC 24.6% of the time; agencies with 250 or more, 71.4%. A domain can be in more than one source (87 are), so the source columns add up to more than 1,051.

By region, Europe is the larger half of the index and the weaker one:

| Region | Graded domains | Grade A | Enforcing DMARC | Grade D or F |
|---|---|---|---|---|
| North America | 370 | 38.6% | 44.3% | 17.3% |
| United Kingdom and Ireland | 191 | 27.7% | 31.4% | 22.5% |
| Rest of Europe | 378 | 23.0% | 28.6% | 23.5% |
| Asia-Pacific | 42 | 31.0% | 38.1% | 28.6% |
| Middle East and Africa | 21 | 23.8% | 33.3% | 33.3% |
| Latin America | 6 | 16.7% | 50.0% | 16.7% |
| Not listed | 43 | 27.9% | 32.6% | 30.2% |

Some of that gap is the sample rather than geography: the European rows come mostly from a directory of small and mid-sized agencies, while the North American rows include two fee-income rankings of the largest firms, and size tracks DMARC closely. Rows under 20 graded domains are flagged in the aggregates file.

## Method

**The population.** Four public lists, read on 12 and 13 December 2026 without a login:

1. The PRovoke Media Global Top 300 PR agency ranking for 2026 (https://www.provokemedia.com/ranking-and-data/global-pr-agency-rankings/2026-pr-agency-rankings/top-300). It gives names, HQ country and headcount, not websites. Each agency's site was looked up and kept only where the homepage named the agency. Agencies whose site could not be confirmed are left out.
2. The O'Dwyer's 2026 rankings of PR firms with major U.S. operations by 2025 net fees (https://www.odwyerpr.com/pr_firm_rankings/independents.htm), with the specialty and city tables it links to: 142 firms. Website, headcount and office address from each firm's public O'Dwyer's profile; 5 profiles listed no website.
3. Clutch's PR firms category (https://clutch.co/pr-firms), pages 1 to 20 in Clutch's default order: 950 unique profiles. Website from the listing's "Visit website" link, or the Clutch profile page. After about 200 profile pages Clutch answered with a bot check, which was not worked around, so 548 listings whose website was only on the profile are not in the index.

4. Sortlist's Public Relations (PR) category for the United Kingdom and 13 European countries (https://www.sortlist.com/public-relations and its country pages; the UK lives on https://www.sortlist.co.uk), read on 13 December 2026. Added to fill the European gap the first three lists left. Sortlist returns HTTP 403 to automated requests, and its listing cards link only to the Sortlist profile, never to the agency's own site, so the category pages were read in a browser and each listing's own fields taken from the listing data embedded in the page: website, HQ address, team size and service mix. Countries were taken in Sortlist's default relevancy order and each was capped rather than read in full: 113 listings from the United Kingdom, 50 from Germany, 49 from France, 35 each from Italy and Spain, 28 each from Belgium and the Netherlands, 25 from Switzerland, 20 each from Austria, Denmark, Ireland and Sweden, 17 from Norway and 11 from Finland. 471 listings of the 7,213 in the category worldwide. No bot check or CAPTCHA appeared at any point, and none was worked around.

Websites are cut to the registrable domain and deduplicated. 14 domains that are not agencies (press release wires and distribution platforms, a review site, call centres and outsourcing groups, a market research firm, a webcasting platform, an IT services company, a software development agency, an e-commerce development agency, a translation agency, a recruitment consultancy) were removed, and 13 dead domains (no A and no MX record) dropped. 1,181 source entries, 1,064 unique domains, 1,051 graded.

**The checks.** The same code as the free email setup checker at https://roimaxi.com/tools/email-setup-checker and the bank and agency indexes: MX records; the SPF record with its includes followed and its DNS lookups counted against the limit of 10 in RFC 7208; the DMARC record, parsed for `p=`, `pct=` and `rua=`; DKIM keys looked for on 10 common selectors. MX, SPF and DMARC are graded. DKIM, BIMI (`default._bimi`), MTA-STS and TLS-RPT (`_smtp._tls`) are reported only.

**DNS.** Cloudflare DNS-over-HTTPS, with Google DNS-over-HTTPS as the fallback, read on 13 December 2026.

## How grades are computed

MX, SPF and DMARC each end in pass, warn or fail. The grade is capped by the worst findings, never averaged:

| Grade | Rule |
|---|---|
| A | no fail, no warn |
| B | one warn |
| C | two or more warns |
| D | one fail |
| F | two or more fails |

DMARC at `p=none` is a warning; a missing DMARC record or a missing MX record is a fail.

## Columns

### `pr-agency-email-readiness-index.csv`

| Column | Description |
|---|---|
| `agency` | Agency name as on the first source that lists it (Clutch, then O'Dwyer's, then PRovoke, then Sortlist). |
| `domain` | The registrable domain that was checked. |
| `grade` | A, B, C, D or F. |
| `hq_country` | Headquarters country from the source listing. A country is named only where 10 or more agencies in the index are headquartered; the rest show `Other (fewer than 10 in the index)`. Empty when the source gives no location. For O'Dwyer's, the U.S. office on the firm's profile; for Sortlist, the HQ on the listing, which is not always in the country whose page listed the agency. |
| `region` | North America; United Kingdom and Ireland; Rest of Europe; Asia-Pacific; Latin America; Middle East and Africa; Not listed. |
| `employees` | Headcount or band as listed by the source. |
| `size_band` | 1 to 9, 10 to 49, 50 to 249, 250 or more employees, or size not listed. |
| `sources` | Which lists the domain came from. |
| `mx_provider` | Inbound mail provider inferred from MX host names only (google, microsoft, other, none and named gateways). |
| `spf_all` | How the SPF record ends: `-all`, `~all`, `?all`, `+all`. Empty when there is no `all` or no record. |
| `spf_lookups` | Estimated DNS lookups needed to evaluate the SPF record. |
| `spf_over_limit` | `yes` when the estimate is over 10. |
| `dmarc_policy` | DMARC `p=`: reject, quarantine, none; `missing` when there is no record; `invalid` when a record could not be parsed. |
| `dmarc_pct` | DMARC `pct=` when set. Empty means not set, which DMARC reads as 100. |
| `dmarc_rua` | `yes` when the record asks for aggregate reports. |
| `dkim_found` | `yes` when a key was found on one of 10 common selectors; `not found` is not proof there is no DKIM. |
| `bimi` | A BIMI record at the default selector. |
| `mta_sts` | `no`, or the MTA-STS policy mode (`enforce`, `testing`) when it could be read, else `yes`. |
| `tls_rpt` | An `_smtp._tls` TXT record. |
| `checked` | Date the records were read (YYYY-MM-DD). |

### `pr-agency-email-readiness-aggregates.csv`

One row per group (`all`, `size`, `region`, `source`). Counts by grade, DMARC policy, SPF error, DKIM, BIMI, MTA-STS, TLS-RPT and inbound mail provider; shares (`_pct`) are percentages of graded domains to one decimal place. `fewer_than_20_graded` flags rows too small to read with confidence.

## Limitations

- **Not a random sample.** The PRovoke and O'Dwyer's lists are the biggest agencies by fee income (O'Dwyer's only firms that submit fees, most of them American), and the Clutch and Sortlist default orders are relevancy orders that include paid placement. The sample leans to large agencies and to agencies that buy directory visibility.
- **Sortlist is a sample of its category, not all of it.** 471 listings of 7,213, from the United Kingdom and the 13 European countries Sortlist offers a location page for, with a cap per country. Countries Sortlist lists without a location page are not covered.
- **Sources not used.** The PRCA member directory (the site's certificate failed in the browser), the PRSA member directory (login) and PRWeek's UK Top 150 (subscribers only).
- **PRovoke websites are a lookup.** The ranking gives names, not domains; a group that runs several brands is graded on the domains its own sites use.
- **The directory categories are broad.** Clutch's and Sortlist's PR categories include SEO, content, events and reputation firms that sell PR among other services; on Sortlist, PR is one service of several for most of them. They are kept as marketing-communications agencies.
- **One domain, one day.** The grade is of the agency's main web domain on 13 December 2026. Agencies may send from other domains, and records change. DKIM is a lower bound; BIMI is read only at the default selector.
- A grade says nothing about an agency's media relations, its clients or the quality of its work.

## Disclosure

ROI Maximizer sells cold email lead generation, including to PR agencies. Its own domain, roimaxi.com, was checked the same way on the same day (grade A) and is kept out of every total.

## Corrections

An agency whose records have changed can ask for a re-check through the canonical page or by opening an issue on this repository.

## How to cite

> ROI Maximizer. *PR & Communications Agency Email Readiness Index*, edition 2026-12b, records read 13 December 2026. https://roimaxi.com/research/pr-agency-email-readiness-index

BibTeX:

```bibtex
@misc{roimaxi_pr_agency_email_readiness_2026_12b,
  author       = {{ROI Maximizer}},
  title        = {PR \& Communications Agency Email Readiness Index, 2026-12b},
  year         = {2026},
  howpublished = {\url{https://roimaxi.com/research/pr-agency-email-readiness-index}},
  note         = {Records read 13 December 2026. CC BY 4.0}
}
```

## Licence

Data: Creative Commons Attribution 4.0 International (CC BY 4.0). Credit "ROI Maximizer" and link to https://roimaxi.com/research/pr-agency-email-readiness-index.

# AP + Telangana Public Data

Public data collected 2026-12-31. No private/personal records.

## Included
- `rera/tg_rera_projects.csv` — Telangana RERA 11,357 projects, 33 districts
- `rera/tg_rera_district_summary.csv`
- `rera/ap_rera_sitemap_801.csv` — AP RERA 801 URL subset (official site unreachable from cloud; full ~7,418 pending)
- `mandals/ap_mandals_688.csv` — AP 688 mandals / 28 districts (secondary, verify vs LGD)
- `hubs/` — commercial hub mandals + market-value samples (secondary)
- `hyderabad/` — 59 core mandals, 163 RRR villages, survey queue (76 real survey numbers), market samples
- `catalogues/catalogs_all_summary.csv` — data.gov.in 12,750 catalogues
- `catalogues/ai_living_labs_datasets_22.csv` — AI Living Labs 22 datasets
- `catalogues/ap_tg_election_files_index.csv`

## Not included (large / in progress)
- PGRS grievances: 99,000 records / 70,239 unique of 694,453, hourly download continuing locally (~56 MB JSON so far)
- Public-data-all archive ~206 MB, data.gov.in raw ~68 MB
- Files >100 MB cannot push to GitHub normally; use Git LFS or GitHub Releases for large archives, split CSVs <50 MB preferred.

## Blockers
- Meebhoomi/Bhu Bharati plot party names: OTP/captcha, one survey at a time, no bulk.
- Market values / prohibited 22-A: village-wise search only, no bulk API.
- AP RERA official list unreachable from cloud at collection time.

Verify before legal/commercial use. Sources are official portals where noted, otherwise secondary.

# lead-enrichment-engine

i built this to take a messy company list and end up with one sqlite file: deduped companies, a few facts from their site and github, a score on two configs, and people with a guessed email.

[signal-to-crm-engine](https://github.com/kanchipareek/signal-to-crm-engine) reads that same file.

python and sqlite. nothing to install. the cleaning, dedupe and scoring rules are sql files, so when a number looks wrong i can open the rule that made it.

## what it does

it loads `data/raw_companies.csv`. names get lowercased and stripped of inc, llc, ltd and the rest. domains lose the scheme and `www`. rows that share a domain are the same company. if there's no domain, the name is the identity.

close names with different domains are not merged. they go on a queue and i type merge or reject. a similarity score never merges a row by itself.

after that it crawls the site, looks up a github org, and asks a model for a few fields from the page text only. a second model pulls people off those pages. emails are patterns from the name and the domain, marked unverified.

two scoring configs live in sql: `generic_b2b_saas` and `devtools_ai_infra`. both cut off at 70. read the `qualified` view. there is an `icp_scores` table and nothing writes it.

## how to run

```
python run.py
```

that runs the steps below, in this order. it stops and waits twice: once for fuzzy company pairs (`m` merge, `r` reject) and once for fuzzy github orgs (`m` accept, `r` reject). on the company prompt, any other key skips the pair and leaves it undecided. the github prompt waits until you type `m` or `r`.

if `data/lead_enrichment.db` already exists, `run.py` refuses to start. `python run.py --force` deletes it and rebuilds.

copy `.env.example` to `.env`. `extract.py` needs `GEMINI_API_KEY` and `extract_contacts.py` needs `GROQ_API_KEY`. if a key is missing, `run.py` skips that step. `GITHUB_TOKEN` is optional. without it the org search just waits longer. `.env` is gitignored.

step by step:

```
python src/init_db.py
python scripts/import_raw.py
python scripts/run_sql.py sql/01_normalize.sql
python scripts/run_sql.py sql/02_exact_dedupe.sql
python scripts/run_sql.py sql/03_near_dupe_queue.sql
python scripts/run_sql.py sql/05_prefix_queue.sql
python scripts/resolve_matches.py
python scripts/run_sql.py sql/04_canonicalize.sql
python scripts/run_sql.py sql/06_crawl_log.sql
python scripts/crawl.py
python scripts/github_find.py
python scripts/github_verify.py
python scripts/github_resolve.py
python scripts/manual_orgs.py
python scripts/github_homepage_links.py
python scripts/github_stats.py
python scripts/extract.py
python scripts/run_sql.py sql/07_score.sql
python scripts/extract_contacts.py
python scripts/generate_candidates.py
```

`src/init_db.py` deletes `data/lead_enrichment.db` if it's already there, then builds it from `sql/schema.sql`. `import_raw.py` always reads `data/raw_companies.csv`. it doesn't take a path.

`05` runs before the review, and `04` runs after it. `04` is what writes the `companies` rows.

tests:

```
python -m unittest discover tests
```

those cover the retry helper and the allowed values for category and sells_to. the run scripts don't call that helper. they still print and retry on their own.

## the rules

`01_normalize.sql` lowercases the name, strips inc / llc / ltd / co and similar, and reduces the domain to a host.

`02_exact_dedupe.sql` groups rows by domain, or by `name:` plus the name when the domain is empty. a later row in the group is an exact match.

`03_near_dupe_queue.sql` queues pairs whose names score 0.75 or higher on `difflib`, when they aren't already the same company and their domains differ (or one domain is missing). it only inserts a row in `match_candidates`.

`05_prefix_queue.sql` also queues a pair when one name starts with the other, or they share a first word, and that word is at least 4 characters. same domain rule. still no merge.

`resolve_matches.py` is the review. `m` folds the two groups together and marks it manual. `r` marks the pair rejected.

`04_canonicalize.sql` inserts one `companies` row per group (the earliest raw row) and a `merge_log` row per raw row.

the crawl hits `https://<domain>/`, then about, careers and product links on the same host. it waits 1.2s between requests and 3s on the same domain, and it checks robots.txt. a failed fetch is a row in `crawl_log` with `ok = 0`. the field stays empty.

github matching:

- `github_find.py` searches orgs. login equals the name or the domain label: `exact`. best name similarity at 0.75 or higher: `fuzzy`. otherwise `none`.
- `github_verify.py` promotes a fuzzy match to `verified` only when the org's blog host equals the company domain.
- `github_resolve.py` asks me to accept (`manual`) or reject the ones still fuzzy. a reject stores `github_rejected_org` and drops the org.
- `manual_orgs.py` writes 18 orgs i found by hand (domain to login, in the script).
- `github_homepage_links.py` prints github links from the homepage text for companies that still have no org. it doesn't save them.
- `github_stats.py` fetches repo stats only for `exact`, `verified` and `manual`. one page of 100 repos. `github_repo_count` is the length of that page. `github_last_push` is the most-starred repo's last push, not the org's latest push.

`extract.py` sends the crawled text to gemini (`gemini-3.8-flash`), one company per call. the prompt may only use that text. a real value needs a short quote from the page. if the page doesn't say it, the answer is `unknown`. categories are dev_tools, ai_infra, data_infra, horizontal_saas, vertical_saas, fintech, security, other, unknown. sells_to is businesses, consumers, both, or unknown.

`extract_contacts.py` sends the same pages to groq (`openai/gpt-oss-120b`). a person is stored only when the name and the title are both in the text, with a quote.

`generate_candidates.py` builds addresses from the name and the domain (`first.last`, `first`, `flast`, `firstl`, `first_last`, `first-last`) and marks them `unverified`. `first.last` ranks highest when there's a last name. `best_email` is that top row. nothing here checks that the inbox exists.

## scoring

`07_score.sql` is the whole score. same features, two weight sets. threshold is 70 for both. a company that sells only to consumers is in `disqualified` and can't qualify. `unknown` is not disqualified. it also doesn't get the sells_to_business points.

| feature | generic_b2b_saas | devtools_ai_infra |
|---|---|---|
| category match | 40 | 35 |
| sells_to_business | 30 | 5 |
| has_tech_signals | 15 | 25 |
| has_size_signal | 10 | |
| stars_100 | 5 | |
| active_github (push in the last 180 days) | | 20 |
| stars_500 | | 15 |

category match for the saas config is horizontal_saas, vertical_saas, fintech or security. for the devtools config it's dev_tools, ai_infra or data_infra.

`company_features`, `company_scores`, `qualified` and `disqualified` are views. `python scripts/score_report.py` prints the counts.

each enriched value is a row in `company_fields`: the value, the source, the url, and when it was collected. no row means it wasn't found. the table and field list is in [docs/CONTRACT.md](docs/CONTRACT.md).

`sql/schema.sql` also creates `signals`, `signal_deliveries`, `signal_candidates` and `webhook_events`, keyed to `companies`. this repo doesn't write them. signal-to-crm-engine does.

## when i ran it

`data/raw_companies.csv` has 230 rows. most are tagged `manual`. the rest are `yc_directory`, `greenhouse_search` and `lever_search`. 12 extra rows share a domain with another row (amplitude and vercel are in there three times, eight other domains twice). i also left lookalikes in on purpose, like linear and linearb, clay and clayton. the fuzzy queue came out to 12 pairs. i rejected all 12. that left 218 companies.

- crawl: 564 attempts, 540 ok, 24 failed, on 23 companies.
- github: 179 orgs. 130 exact, 31 verified from the org's site, 18 from the hand list. 39 with none. search had proposed 71 lookalikes. domain check kept 31. i rejected the other 40.
- extraction: 218 calls, one per company.
- qualified: 59 on generic_b2b_saas, 79 on devtools_ai_infra.
- people: 142, across 29 companies. 25 of the 138 qualified companies had someone to email.

on the extraction check i labelled 50 companies first (`data/eval_set.csv`, `data/eval_labels.csv`). 45 had page text. 154 fields were filled and all 154 quotes were in the page. my labels agreed on 38 of those 45. accepting every company would have agreed on all 45, because this list is mostly companies i'd keep. the disagreements were the model saying unknown for who they sell to. so unknown stays in, and just loses the audience weight. 30 points on the saas config, 5 on devtools.

the scoring check is not a test of whether the config is the right one. `scripts/make_scoring_eval.py` takes 10 qualified, 10 within 15 points under the cutoff, and 10 below that, per config. `scripts/apply_labels.py` then labels yes or no from the extracted category, and unknown still counts as a yes. i could see the scores while labelling, and i moved the threshold on these same 60 pairs.

| config | n | tp | fp | fn | tn | precision | recall |
|---|---|---|---|---|---|---|---|
| devtools_ai_infra | 30 | 20 | 0 | 9 | 1 | 1.00 | 0.69 |
| generic_b2b_saas | 30 | 10 | 0 | 0 | 20 | 1.00 | 1.00 |

don't read too much into the 1.00s. the labels use the same category split as the score, so this checks that the sql matches the definition. 30 pairs each, so one label moves the number. devtools had 20 predicted yeses and saas had 10, with no false positives, so a 95% lower bound on that precision is about 0.83 and 0.69.

`python scripts/eval_extraction.py` and `python scripts/eval_scoring.py` print those checks. they need the database from a run.

## what's not great yet

- the 130 exact github matches are name equality. they are not checked against the org's site. notion matched `notion`, an unrelated org called trove. notion's org is `makenotion`. only verified and manual have a reason attached.
- `github_last_push` is the most-starred repo on the first page of 100, not the org's latest push, and `github_repo_count` stops at 100. for amplitude that stored `2023-12-12` while the org last pushed `2026-11-03`. fixing it changes `active_github`, so the qualified counts would move. it needs a fresh stats pull, not a one-line patch.
- 33 companies came back `sells_to = unknown`. i haven't checked them by hand. they lose the audience points.
- 113 of the 138 qualified companies have no person. the emails that do exist are guesses.
- `src/` has logging, retry, typed field checks and config. tests cover retry and the field checks. the run scripts don't use them yet.
- `scripts/test_idempotency.py` re-runs the sql and compares company and candidate counts. that only says a second pass on the same file doesn't add rows.
- no tests around the http calls.

why domain beats name, and why a score never merges on its own, is in `decisions.md`.

## files

```
data/      raw_companies.csv, eval_set.csv, eval_labels.csv
sql/       schema.sql, 01_normalize through 07_score
scripts/   import, crawl, github, extract, score, contacts
src/       init_db.py, env.py, and the helpers the scripts don't call yet
tests/     test_core.py
docs/      CONTRACT.md
run.py
decisions.md
```

## license

mit. see license.

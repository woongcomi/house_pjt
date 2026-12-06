# How much have Seoul apartments risen?

[한국어](README.md) | **English**

A web service that shows, from official Korean government transaction data, how much every apartment complex in Seoul rose or fell over **any period you choose**, and **where it ranks in its neighborhood**.

Live: https://house-pjt.vercel.app

Existing real-estate apps show one complex's price chart well, but cannot answer *"over the period I pick, how much did this complex move, and where does that put it within its district?"* This project fills that gap.

---

## What you can see

| | |
|---|---|
| **Any period** | Any month range from January 2006 to today |
| **Four metrics** | Period return · price range (volatility) · drawdown from peak · rebound from trough |
| **Neighborhood rank** | Rank within the chosen district (gu) or all of Seoul |
| **Map** | Red where prices rose, blue where they fell; dot size shows trading volume |
| **Dashboard** | District comparison, return distribution, volatility × return scatter, comparison by building age, timing of peaks |

---

## Data

**Source**: [Ministry of Land, Infrastructure and Transport (MOLIT) apartment sale transaction data, via data.go.kr](https://www.data.go.kr/data/15126468/openapi.do)

These are **reported, closed transaction prices**, not asking prices. All 25 districts of Seoul are collected from January 2006 onward.

```
Raw transactions     1,436,299
After cleaning       1,399,794 (97.5%)
Complexes                9,255
Aggregated rows        497,571 (complex × month)
```

### Cleaning rules

| Rule | Why |
|---|---|
| Drop cancelled deals (`cdealType='O'`) | Fake high-price reports would contaminate peaks |
| Drop direct (non-broker) deals | Gifts and related-party deals distort troughs |
| Drop land-lease units (`landLeaseholdGbn='Y'`) | Different ownership structure; price per area is not comparable |
| Drop MAD outliers (\|z\| > 3.5) | Removes digit-entry errors; a 0.05 floor keeps legitimate low-floor or large-unit deals |

### Known limitations

- **Price per pyeong uses exclusive area.** Most Korean portals use supply area, so numbers here look about 30% higher.
- **The last two months are still being reported** and will keep changing.
- **Cancellation flags do not exist before February 2020**, so cancelled deals from that era cannot be filtered.
- The transaction API has no coordinates; addresses are geocoded with the Kakao Local API.

---

## Metric definitions

Period `[T0, T1]`; the series is a mix-adjusted index `P(t)` (10,000 KRW per pyeong, exclusive area).

```
Return            P(T1) / P(T0) − 1
Range             P_max / P_min − 1          (ignores time order)
From peak         P(T1) / P_max − 1          (≤ 0)
From trough       P(T1) / P_min − 1          (≥ 0)
Max drawdown      min_t ( P(t) / running max − 1 )
```

### Two design decisions

**1. Unit-size mix adjustment.** If a complex trades only 59㎡ units in March and only 84㎡ units in April, it looks like **−11.5% in a month** even when nothing changed, because small units have a higher price per area. A two-pass estimate of unit-type fixed effects removes this. It is a robust, median-based approximation of the hedonic regression `ln p = α_t + β_b + ε`, which is more stable on sparse data and needs no extra dependencies. See `pipeline/tests/test_aggregate.py`.

**2. Anchoring to T0 / T1.** Using each complex's "first trade in the period" as the start would make complexes with different effective periods compete in one ranking. Instead, values are anchored at T0/T1, carried forward up to 6 months (backward up to 2) when a month has no trades, and **the staleness is shown on screen**. Peaks and troughs are taken only from months with actual trades.

### Ranking eligibility

```
≥ 5 trades in the period  AND  ≥ 3 observed months
AND anchor staleness ≤ 6 months  AND  ≥ 20 lifetime trades
```

Only about 30% of complexes qualify, but they account for **84% of actual trading volume**. Complexes that do not qualify are still listed in a collapsible section.

---

## Architecture

```
pipeline/          Python — collect, clean, aggregate, export
  collect.py       Collection orchestration (incremental, resumable, quota guard)
  fetch.py         HTTP with retry/backoff and raw XML cache
  clean.py         Filters + MAD outliers
  aggregate.py     Mix-adjusted aggregation  ← core of accuracy
  metrics.py       Metric engine (reference implementation)
  geocode.py       Address → coordinates (Kakao Local API)
  export.py        Builds web/public/data/*.json

web/               Next.js (App Router, static export)
  lib/metrics.ts   1:1 mirror of pipeline/metrics.py
  lib/series.ts    Columnar (CSR) time-series decoder
  components/      UI, SVG charts, Kakao Map
```

**All computation runs in the browser.** Because the period is free-form, a server would have to scan everything per request anyway. Static JSON on a CDN means zero server cost and no server to break.

`pipeline/metrics.py` and `web/lib/metrics.ts` are verified against the **same golden fixture** (`pipeline/tests/fixtures/golden_metrics.json`), so the two implementations cannot drift apart silently.

---

## Running it

### Keys

```bash
# .env
DATA_GO_KR_KEY=            # data.go.kr API key (Decoding)
KAKAO_REST_KEY=            # Kakao REST key (geocoding)
NEXT_PUBLIC_KAKAO_JS_KEY=  # Kakao JS key (map)
```

In the Kakao developer console, turn **Kakao Map activation ON**; the map and the Local API share that setting.

### Data pipeline

```bash
python -m venv .venv && .venv/Scripts/python -m pip install -r pipeline/requirements.txt

export PYTHONPATH=pipeline
python pipeline/probe.py          # inspect API response structure
python pipeline/collect.py --all  # full collection (~6,200 calls / ~30 min)
python pipeline/build.py          # clean + aggregate
python pipeline/geocode.py        # coordinates
python pipeline/export.py         # JSON output
```

Collection resumes from `fetch_log` if interrupted. Raw XML is kept in `data/raw/`, so parsing changes can be replayed without calling the API again (`--from-cache`).

### Web

```bash
cd web && npm install
npm run dev     # http://localhost:3000
npm test        # golden metric tests
```

### Tests

```bash
.venv/Scripts/python -m pytest pipeline/tests/ -q   # metrics + mix adjustment
cd web && npm test                                   # TypeScript mirror
```

---

## Updates

`.github/workflows/weekly-update.yml` fetches the latest transactions and redeploys. Because transactions may be reported up to 30 days after the contract, the most recent 4 months are re-fetched each time.

Repository secrets `DATA_GO_KR_KEY` and `KAKAO_REST_KEY` are required.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and attribution

Code is released under the [MIT License](LICENSE).

Transaction data is provided by MOLIT via data.go.kr. Figures are based on reported transactions and may differ from market prices. Check the original source ([MOLIT real transaction price system](https://rt.molit.go.kr)) before making any investment decision.

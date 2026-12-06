# Contributing / 기여 가이드

Thanks for your interest in improving this project. Issues and pull requests are welcome in Korean or English.

이 프로젝트에 관심 가져 주셔서 감사합니다. 이슈와 PR은 한국어·영어 모두 환영합니다.

## Ways to contribute / 기여 방법

- **Bug reports / 버그 제보** — wrong numbers, broken charts, map issues. Please include the complex, district and period you selected.
- **Data quality / 데이터 품질** — suspicious transactions that slipped through cleaning, or valid ones that were dropped.
- **Features / 기능 제안** — open an issue first so we can discuss scope before you write code.
- **Docs / 문서** — typos, clearer explanations, translations.

## Development setup / 개발 환경

See [README.md](README.md#실행) (Korean) or [README.en.md](README.en.md#running-it) (English) for full setup.

```bash
# Pipeline (Python)
python -m venv .venv && .venv/Scripts/python -m pip install -r pipeline/requirements.txt
.venv/Scripts/python -m pytest pipeline/tests/ -q

# Web (Next.js)
cd web && npm install
npm run dev
npm test
```

You need your own API keys in `.env` (see `.env.example`). **Never commit `.env` or any key.**

`.env` 에 본인 API 키가 필요합니다(`.env.example` 참고). **키나 `.env` 는 절대 커밋하지 마세요.**

## Rules that keep the numbers right / 수치 정확성을 위한 규칙

1. `pipeline/metrics.py` and `web/lib/metrics.ts` must stay 1:1. If you change a metric, change both and update the golden fixture `pipeline/tests/fixtures/golden_metrics.json`.
2. Changes to cleaning (`clean.py`) or aggregation (`aggregate.py`) need a test and a short note in the PR explaining the effect on results.
3. Do not commit raw data, the SQLite database, or anything under `data/raw/`.

## Pull requests

1. Fork and create a branch from `main`.
2. Keep each PR focused on one change.
3. Make sure both test suites pass.
4. Describe what changed and why; screenshots help for UI changes.

## License / 라이선스

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).

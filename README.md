# CoinAfrique Senegal: animal listings scraper and dashboard

A Streamlit app that collects animal listings (dogs, sheep, poultry and others) from [CoinAfrique Senegal](https://sn.coinafrique.com), cleans them, stores them in a SQLite database and explores them in a dashboard.

Author: Christian Mugeni Kanza, Master's in AI & Data Science (course project).

## What it does

The app (`app.py`) has four pages:

1. **BeautifulSoup scraping:** choose categories and a number of pages, then collect listings live.
2. **WebScraper CSV import:** load and clean a CSV exported with the Web Scraper browser extension.
3. **Analytics dashboard:** prices, categories and locations, with Plotly charts.
4. **Evaluation:** a link to the course's feedback form (KoboToolbox).

## How it works

| File | Role |
|---|---|
| `scraper.py` | Downloads listing pages with `requests`, parses them with BeautifulSoup (several fallback selectors), waits 0.8 s between pages, cleans prices and removes duplicates. |
| `database.py` | Creates and reads a local SQLite database (`coinafrique.db`) with three tables: raw listings, cleaned listings, evaluations. |
| `app.py` | The Streamlit interface. |
| `utils/scraping_des_données_avec_bs4.ipynb` | Exploration notebook used to build the scraper. |
| `data/listings_sample.csv` | A cleaned sample of 1,066 listings (title, price, location, category), produced with the project's own cleaning function. |

## Run it locally

```bash
git clone https://github.com/ChissKanza/project_scraping_coinafrique.git
cd project_scraping_coinafrique
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

The app opens at http://localhost:8501. The SQLite database is created on first run.

## About the data

- The sample in `data/` keeps only listing information: title, raw and numeric price, location, category. It contains no links to sellers' profiles.
- Earlier commits of this repository held the raw scraping exports, which included those links. They are no longer in the current version.
- The scraper is meant for occasional, small-scale use for learning. If you reuse it, respect CoinAfrique's terms of use and keep a delay between requests.
- The site's HTML can change at any time, which would break the selectors in `scraper.py`.

## Limitations

- No automated tests yet.
- Prices "on request" (*Prix sur demande*) cannot be analysed and are kept as empty values.

## License

MIT, see [LICENSE](LICENSE).

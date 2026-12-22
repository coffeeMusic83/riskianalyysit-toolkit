# Risk Analysis Toolkit — learning project

A portfolio/practice project that demonstrates techniques used in tools
that fight human trafficking. All data is synthetic (made up) — the
project does not process or collect real listings, personal data or
images.

## Why synthetic data?

Collecting and processing real data in this field requires cooperation
with expert organisations and authorities — an individual developer
should not scrape or store real listings or images. This project
teaches the techniques needed in tasks and projects like these.

## Modules

| File | What it teaches |
|---|---|
| `synthetic_data.py` | Generating practice data (Faker) |
| `data_loader.py` | Data loading interface — separates the data source from the analysis logic, see "Using real data" below |
| `risk_classifier.py` | Text classification: TF-IDF + logistic regression, model explainability |
| `image_dedup.py` | Duplicate image detection based on perceptual hashing |
| `network_analysis.py` | Graph-based entity clustering (networkx) |
| `dashboard.py` | Streamlit user interface that brings everything together |

## Installation (from GitHub)

```bash
git clone https://github.com/coffeeMusic83/riskianalyysit-toolkit.git
cd riskianalyysit-toolkit
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Usage

```bash
python synthetic_data.py       # creates synthetic_listings.csv
python risk_classifier.py      # trains and tests the model
python network_analysis.py     # finds clusters, draws the network
python image_dedup.py sample_images   # image matching

streamlit run dashboard.py     # the whole demo in one view
```

## Next steps — joining real work

Once the techniques are mastered, the most effective way to really help
is to join existing initiatives that already have access to real data
and connections to the authorities:

- Tech Against Trafficking – a technology industry coalition
- Thorn – child protection and anti-trafficking technology, the Spotlight tool
- Marinus Analytics (Traffic Jam) – a commercial example of technology in this field
- DataKind – connects data experts with non-profits ("data for good")
- National assistance systems for victims of human trafficking and police tip lines

In Finland, suspicions can also be reported directly to the police or
to the Assistance System for Victims of Human Trafficking.

## Using real data

Using real data always requires a proper legal basis for processing (GDPR),
usually cooperation with or permission from an authority or organisation.
This repository does not contain or provide any web scraping or
data collection logic — it assumes that the data has already been
collected lawfully and is available.

**What changes in the code when data is available:**

All data loading is isolated in `data_loader.py`.
The rest of the analysis code (`risk_classifier.py`, `network_analysis.py`,
`image_dedup.py`, `dashboard.py`) does not need to change, as long as
the new data follows the same format (the schema is documented at the
start of `data_loader.py`: columns `id`, `text`, optionally
`phone`, `email`, `label`).

Option A — the data is already a CSV file (e.g. exported from the
organisation's own system):
```python
from data_loader import load_from_csv
df = load_from_csv("path/to/real_data.csv")
```

Option B — the data is fetched from the organisation's internal, access-controlled
API: use the `load_from_internal_api()` function in `data_loader.py`
as a template and adapt it to that organisation's API.
The API key is always read from an environment variable, never hard-coded
in a file.

In `dashboard.py`, the line
```python
st.session_state.df = generate_listings(300)
```
is then replaced with
```python
st.session_state.df = load_from_csv("path/to/real_data.csv")
```

Before production use, also:
- Retrain the `risk_classifier.py` model on data validated by
  experts — a model trained on synthetic data is not
  accurate enough for real use
- Add a reporting channel that securely routes findings to an expert
  for review (this demo only shows the results on the dashboard and
  does not report anywhere)
- Ensure security (access control, encryption at rest and in transit) before
  any personal data is stored

## Ethical note

Models like these can produce false positives and false negatives.
In real use, the results must never be the only basis for
decisions — they are always passed on to experts for review.

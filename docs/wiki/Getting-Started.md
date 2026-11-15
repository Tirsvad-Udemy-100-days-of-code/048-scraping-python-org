**English** · [Dansk](Getting-Started-da) · [Bahasa Melayu](Getting-Started-ms)

# Getting Started

## Requirements

Python 3.12 or newer and Google Chrome (Selenium Manager downloads a matching driver by itself). The only runtime dependency is `selenium`; the checks use `pytest`, `ruff` and `mypy`.

## Setup

```bash
git clone https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org.git
cd 048-scraping-python-org
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash; Linux/macOS: .venv/bin/activate
pip install -e . --group dev
```

## Run

```bash
python -m scraping_python_org
```

This opens python.org in headless Chrome, reads the five upcoming events and prints them as a dictionary. It needs an internet connection.

## Tests

```bash
python -m pytest
```

The tests do not contact python.org. The unit tests use a fake event source; one test starts headless Chrome on a saved page (`tests/fixtures/python_org_events.html`). Skip that test with `python -m pytest -m "not browser"`.

## Licence

The code is licensed under the GNU Affero General Public License v3.0 only (AGPL-3.0-only). See the `LICENSE` file.

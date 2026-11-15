[English](Getting-Started) · **Dansk** · [Bahasa Melayu](Getting-Started-ms)

# Kom godt i gang

## Krav

Python 3.12 eller nyere og Google Chrome (Selenium Manager henter selv en passende driver). Den eneste afhængighed ved kørsel er `selenium`; kontrollerne bruger `pytest`, `ruff` og `mypy`.

## Opsætning

```bash
git clone https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org.git
cd 048-scraping-python-org
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash; Linux/macOS: .venv/bin/activate
pip install -e . --group dev
```

## Kør

```bash
python -m scraping_python_org
```

Det åbner python.org i headless Chrome, læser de fem kommende begivenheder og udskriver dem som en dictionary. Det kræver en internetforbindelse.

## Tests

```bash
python -m pytest
```

Testene kontakter ikke python.org. Enhedstestene bruger en falsk begivenhedskilde; én test starter headless Chrome på en gemt side (`tests/fixtures/python_org_events.html`). Spring den test over med `python -m pytest -m "not browser"`.

## Licens

Koden er udgivet under licensen GNU Affero General Public License v3.0 only (AGPL-3.0-only). Se filen `LICENSE`.

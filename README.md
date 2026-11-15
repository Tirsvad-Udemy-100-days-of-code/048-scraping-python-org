# 🚀 048 – Scraping python.org with Selenium

Day 48 of Udemy's *100 Days of Code: The Complete Python Pro Bootcamp*: scrape
the five upcoming events from [python.org](https://www.python.org/) with
Selenium and print them as a dictionary. This is a modernised version of the
original solution.

## 📚 Table of Contents

- [Overview](#-overview)
- [Requirements](#-requirements)
- [Setup](#-setup)
- [Run](#-run)
- [Tests](#-tests)
- [License](#-license)
- [Links](#-links)
- [Appendix: Project documents](#-appendix-project-documents)

## 🧭 Overview

The program opens python.org in headless Chrome, reads the *Upcoming Events*
widget and prints:

```python
{0: {'time': '2026-10-29', 'name': 'PyConFR 2026'}, 1: {...}, ..., 4: {...}}
```

| Path | Purpose |
| --- | --- |
| `src/scraping_python_org/domain` | The `Event` value object |
| `src/scraping_python_org/application` | The use case and the `EventSource` port |
| `src/scraping_python_org/infrastructure` | Selenium and Chrome adapters |
| `src/scraping_python_org/presentation` | Command line entry point and screenshot capture |
| `tests/` | Unit tests and a headless browser test against a saved page |
| `docs/wiki/` | Wiki in English, Danish and Bahasa Malaysia |

### The lecture steps

**1. Open the page.** python.org loads in the browser.

![Step 1: python.org home page](docs/screenshots/01-python-org-home.png)

**2. Locate the widget.** Inspect the page: the events sit in the
`.event-widget` element, each in an `li` with a `time` and an `a` tag.

![Step 2: the Upcoming Events widget](docs/screenshots/02-event-widget.png)

**3. Select the five list items** with the CSS selector `.event-widget li`
(outlined in red).

![Step 3: the five list items selected](docs/screenshots/03-event-list-highlighted.png)

**4. Build the dictionary** with a `for` loop and print it.

![Step 4: the printed dictionary](docs/screenshots/04-output-dictionary.png)

What each step teaches is in the [wiki](docs/wiki/Home.md).

## 📋 Requirements

- Python 3.12 or newer (developed on 3.13).
- Google Chrome. Selenium Manager downloads a matching driver by itself.

## 🛠️ Setup

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash; on Linux/macOS: .venv/bin/activate
pip install -e . --group dev
```

## ▶️ Run

```bash
python -m scraping_python_org
```

Regenerate the screenshots:

```bash
python -m scraping_python_org.presentation.screenshots
```

## 🧪 Tests

```bash
pytest
```

The `browser` test starts headless Chrome on a saved HTML page; skip it with
`pytest -m "not browser"`.

## 📄 License

[GNU Affero General Public License v3.0 only (AGPL-3.0-only)][license]. See [LICENSE][license].

## 🔗 Links

- [Repository][repository]
- [Documentation][documentation]
- [Issue tracker][issues]

More in the wiki, in three languages:
[English](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org/wiki/Home) ·
[Dansk](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org/wiki/Home-da) ·
[Bahasa Melayu](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org/wiki/Home-ms).

## 📎 Appendix: Project documents

The documents a newcomer needs, in reading order.

| Document | What it tells you |
| --- | --- |
| [Business Case][BC-001] | Why the project exists, its scope and success criteria |
| [Stakeholder Analysis][SA-001] | Who is involved; the stakeholder IDs used for owners and reviewers |
| [Project Plan][PP-001] | The gateways and their schedule |
| [Milestones][milestones] | One document per gateway: Go/No-Go criteria and tasks |
| [Artifact registry][registry] | Where each artifact type lives, the next version, the PO language and domain |
| [Traceability matrix][TM-001] | How the artifacts link and when each was last reviewed |

---

[repository]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org
[documentation]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org/wiki
[issues]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org/issues
[license]: ./LICENSE
[BC-001]: ./docs/business-case.md
[SA-001]: ./docs/stakeholder-analysis.md
[PP-001]: ./docs/project-plan.md
[milestones]: ./docs/milestones/
[registry]: ./docs/artifact-registry.md
[TM-001]: ./docs/sqa/traceability-matrix.md

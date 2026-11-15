[English](Getting-Started) · [Dansk](Getting-Started-da) · **Bahasa Melayu**

# Bermula

## Keperluan

Python 3.12 atau lebih baharu dan Google Chrome (Selenium Manager memuat turun pemacu yang sepadan sendiri). Satu-satunya kebergantungan semasa larian ialah `selenium`; semakan menggunakan `pytest`, `ruff` dan `mypy`.

## Persediaan

```bash
git clone https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/048-scraping-python-org.git
cd 048-scraping-python-org
python -m venv .venv
source .venv/Scripts/activate   # Windows Git Bash; Linux/macOS: .venv/bin/activate
pip install -e . --group dev
```

## Jalankan

```bash
python -m scraping_python_org
```

Ini membuka python.org dalam Chrome headless, membaca lima acara akan datang dan mencetaknya sebagai kamus. Ia memerlukan sambungan internet.

## Ujian

```bash
python -m pytest
```

Ujian tidak menghubungi python.org. Ujian unit menggunakan sumber acara palsu; satu ujian memulakan Chrome headless pada halaman tersimpan (`tests/fixtures/python_org_events.html`). Langkau ujian itu dengan `python -m pytest -m "not browser"`.

## Lesen

Kod ini dilesenkan di bawah GNU Affero General Public License v3.0 only (AGPL-3.0-only). Lihat fail `LICENSE`.

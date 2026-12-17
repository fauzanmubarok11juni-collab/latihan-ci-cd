# Latihan CI/CD — Pipeline Automasi Python

Repository ini berisi implementasi latihan dan tugas akhir automasi CI/CD menggunakan **Python**, **pre-commit**, **Ruff**, **Black**, **pytest**, dan **GitHub Actions**.

## Menjalankan Lint, Format Check, dan Test Secara Lokal

Aktifkan virtual environment terlebih dahulu, lalu jalankan perintah berikut:

### 1. Linting (Ruff)
```bash
ruff check .
```

### 2. Format Check (Black)
```bash
black --check .
```

### 3. Unit Test & Coverage (pytest)
```bash
pytest --cov=. --cov-fail-under=80
```

### 4. Pre-commit Hook
Pastikan hook sudah terpasang dengan `pre-commit install`. Untuk menjalankan pengecekan pada seluruh file secara manual:
```bash
pre-commit run --all-files
```

## Ringkasan Pipeline CI

Workflow CI didefinisikan pada [`.github/workflows/ci.yml`](.github/workflows/ci.yml) dengan nama **CI - Code Quality** dan berjalan otomatis pada setiap event `push` dan `pull_request` ke branch `main`.

Tahapan pada job `quality` (`ubuntu-latest`, Python `3.11`):
1. **Checkout repository** (`actions/checkout@v4`)
2. **Setup Python & cache pip** (`actions/setup-python@v5`)
3. **Install dependencies** (`pip install -r requirements.txt`)
4. **Lint (Ruff)** (`ruff check .`)
5. **Format Check (Black)** (`black --check .`)
6. **Run Tests with Coverage** (`pytest --cov=. --cov-report=xml --cov-fail-under=80`)

## Threshold Coverage

- **Minimum coverage threshold:** **80%** (`--cov-fail-under=80`)
- Jika total test coverage berada di bawah 80%, langkah `Run Tests with Coverage` akan gagal dan Pull Request tidak dapat di-merge ketika branch protection aktif.

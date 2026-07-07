# Divya Foods — Seed Scripts

Standalone MongoDB seeding scripts for the [Divya Foods](https://github.com/gopalchaudhary101/divya-foods) marketplace. Split out of the main app repo since they're one-off data tools, not part of the running application.

## Scripts

- **`seed_products.py`** — the original seeder: 8 categories and ~14 products, images via deterministic Lorem Picsum placeholders.
- **`seed_db.py`** — the current, more complete seeder: 7 categories and 145 products, images referencing local `/assets/products/...` paths (see the main repo's `scripts/download_images.py` for generating those).

Both are safe to re-run — they upsert by slug instead of duplicating existing documents.

## Setup

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
cp .env.example .env
# fill in MONGODB_URL / DATABASE_NAME in .env
```

## Usage

```bash
python seed_products.py

python seed_db.py                # upsert (default)
python seed_db.py --wipe         # drop existing products + categories first
python seed_db.py --cats         # categories only
python seed_db.py --products     # products only (categories must already exist)
```

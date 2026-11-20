# PicSearcher — Knowledge Base

**Generated:** 2026-07-02
**Stack:** Flask 3.1 + Jinja2 + Tailwind CSS 3 + MySQL + FAISS + CLIP

## OVERVIEW

Web-based image search engine using CLIP embeddings (text + image) with FAISS vector index and MySQL metadata store. Supports tag-based (exact/fuzzy), natural language (M-CLIP), and image similarity search (OpenCLIP).

## STRUCTURE

```
PicSearcher/
├── app.py                 # Flask entry: routes, CLIP/FAISS search, image upload
├── modules.py             # DB helpers (MySQL), auth (Flask-Login), thumbnail gen
├── templates/             # Jinja2 templates (base → per-page, partials in modules/)
├── static/                # Tailwind CSS output, JS (global.js), fonts, SVG icons
├── tools/                 # Image tagging pipeline (WD14 tagger) + NLP utilities
├── test/                  # Locust load tests + thesis benchmark scripts
└── config.ini             # DB creds, search params, gallery filter list
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Add/change a route | `app.py` | Flask decorators, globals `vector_index`, `text_model` |
| Add DB query | `modules.py` | MySQL connector, `MImage`, `DB_CONFIG` from config.ini |
| Modify search | `app.py:search_by_text()` / `modules.py:search_images_by_tags()` | FAISS index / SQL tag matching |
| Change UI template | `templates/*.html` | Jinja2 blocks, single-page JS-driven UX |
| Add frontend JS | `static/js/global.js` | Toast/prompt system, multi-select, tag/gallery CRUD |
| Change CSS | `static/src/input.css` → Tailwind build | `npm run create-css` recompiles |
| Image upload flow | `app.py:upload_images()` + `insert_imgs()` | FAISS + MySQL transactional insert |
| Gallery management | `app.py` routes + `modules.py` | Protected galleries (`所有图片`, `未归类`, `上传图片`) |
| Tag management | `app.py:add_tag()` / `remove_tag()` → `modules.py` | Orphan tag cleanup on delete |
| Config | `config.ini` | `DB_CONFIG`, `top_k`, `top_p`, `per_page`, `ignored_galleries` |

## CODE MAP

| Symbol | Type | File | Role |
|--------|------|------|------|
| `app.py` | Flask app | `./app.py` | All HTTP routes, model globals, FAISS CRUD |
| `modules.py` | Module | `./modules.py` | DB queries, `User`/`MImage` models, `LoginForm`, thumbnail gen |
| `global.js` | JS | `./static/js/global.js` | Toast, prompt, tag/gallery/like CRUD, multi-select state |
| `search_by_text()` | Function | `app.py:65` | NLP search via M-CLIP + FAISS |
| `search_image_by_image()` | Function | `app.py:93` | Image similarity via OpenCLIP + FAISS |
| `insert_imgs()` | Function | `app.py:139` | Batch FAISS + MySQL atomic insert |
| `search_images_by_tags()` | Function | `modules.py:567` | SQL tag search (exact / fuzzy) |
| `get_cache_image_path()` | Function | `modules.py:143` | Thumbnail gen (WebP, 2-level hash dir) |

## CONVENTIONS

- **Chinese comments** throughout Python/JS codebase
- **`print()` logging** — no logging framework; Chinese `[操作]` prefix for user actions
- **Session-based state**: `DarkMode`, `EXACTMATCH`, `NLP_MATCH`, `PHONEUA` stored in Flask session
- **Global modules import**: `from modules import *` in `app.py` (flat namespace)
- **Protected galleries** ("所有图片", "未归类", "上传图片") enforced in `modules.py`
- **FAISS + MySQL dual-write**: transactional consistency via explicit rollback on failure
- **Config**: single `config.ini` read at module load; `DB_CONFIG` is a raw dict

## ANTI-PATTERNS

- `from modules import *` — pollutes `app.py` namespace
- Global mutable state (`vector_index`, `ALL_GALLERIES`, `latest_results`) — not thread-safe
- Direct `mysql.connector` connections per-request (no connection pool)
- No type annotations on route handlers
- `calculate_image_hash()` uses MD5 on filepath string, not file content
- `app.secret_key = "supersecret"` — hardcoded secret

## COMMANDS

```bash
# Run dev server (port 12000, threaded)
python app.py

# Rebuild Tailwind CSS
npm run create-css

# Install Python deps
pip install -r requirements.txt

# DB setup
mysql -u root -p -e "CREATE DATABASE picSearcher;"
mysql -u root -p picSearcher < images.sql

# Run Locust load test (install locust first)
locust -f test/locust_test.py

# Run thesis benchmarks (conda env webdev)
python test/benchmark.py
```

## NOTES

- Server listens on `http://localhost:12000` (hardcoded in `app.py:1294`)
- FAISS index file `image_vector_db.index` loaded at startup
- M-CLIP + OpenCLIP models loaded at startup (HF mirror `hf-mirror.com`)
- Dark mode defaults to `True` on first visit
- Uploaded images saved to `./upload/` as JPEG

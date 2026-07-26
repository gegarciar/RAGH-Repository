# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository structure

This is an umbrella repo (`RAGH-Repository`) that holds independent sub-projects at its root, each with its own git history/remote. Currently:

- `finanzas-app/` — a Python personal-finance app (console + Streamlit dashboard) backed by SQLite. This is the only sub-project with code as of this writing; treat it as its own working directory rather than as part of a shared build.

When adding a new sub-project, give it its own top-level folder rather than mixing it into an existing one.

## finanzas-app

Console app (`main.py`) and a Streamlit dashboard (`app.py`) sharing the same SQLite database (`data/finanzas.db`, created on first run, gitignored — never commit it) through `db.py` (connection/schema), `models.py` (CRUD on the `transactions` table), and `reports.py` (summaries + matplotlib charts).

### Commands (run from `finanzas-app/`)

```bash
python -m venv venv && source venv/bin/activate   # or venv\Scripts\Activate.ps1 on Windows
pip install -r requirements.txt                    # runtime deps: matplotlib, streamlit, pandas, altair
pip install -r requirements-dev.txt                 # adds pytest

python main.py                                      # console menu
streamlit run app.py                                 # web dashboard

pytest                                               # full suite
pytest tests/test_models.py                          # single file
pytest tests/test_models.py::test_agregar_transaccion # single test
```

CI runs `pytest` on every push/PR via `.github/workflows/tests.yml`.

### Architecture notes

- `transactions` is the only table: `fecha` (TEXT, `YYYY-MM-DD`), `tipo` (`ingreso`|`gasto`, CHECK-constrained), `monto` (REAL, must be > 0), `categoria`, `descripcion` (nullable).
- All business logic (validation, CRUD, aggregation) lives in `models.py`/`reports.py`; both `main.py` and `app.py` are thin presentation layers over the same functions — extend those modules rather than duplicating logic in either UI.
- Tests never touch the real database: `tests/conftest.py` monkeypatches `db.DB_DIR`/`db.DB_PATH` to a `tmp_path` for every test via an autouse fixture.
- `app.py` caches `models.listar_transacciones()` with `st.cache_data(ttl=5)`; after any write, call `cargar_transacciones.clear()` (see `limpiar_cache_y_recargar`) so the dashboard reflects the change instead of showing stale cached data.
- Chart colors in `app.py` follow a fixed categorical order (blue = ingreso, orange = gasto) rather than being auto-assigned — keep new series colors consistent with that convention instead of letting a charting library pick them.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository structure

This is an umbrella repo (`RAGH-Repository`) that holds independent sub-projects at its root, each with its own git history/remote. Currently:

- `finanzas-app/` — Python personal-finance app (console + Streamlit dashboard) backed by SQLite. No authentication — assumes a trusted single user running it locally.
- `finanzas-app-web/` — a fork of `finanzas-app`, identical business logic, with OIDC login (`st.login()`) added so the dashboard can be exposed on the web. Has its own git history; changes to shared logic (`models.py`, `reports.py`, `utils/graficas.py`, etc.) generally need to be applied to both projects by hand — there's no shared package between them.
- `finanzas-importador/` — standalone tool (own git history) that converts a bank statement PDF into a CSV matching finanzas-app-web's transaction schema, with a mandatory manual-review step before export. No authentication (local-only tool by design). See its own section below.
- `presupuesto-app/` — Streamlit dashboard (own git history, remote at `github.com/gegarciar/presupuesto-app`) for manual monthly budget capture per business unit, comparing historical years against a forecast year generated from interannual growth + monthly seasonality. Unrelated schema/domain to the finanzas-app family (P&L line items, not personal transactions) — no shared code between them.

Treat each sub-project as its own working directory. When adding a new sub-project, give it its own top-level folder rather than mixing it into an existing one.

## finanzas-app / finanzas-app-web (shared architecture)

Console app (`main.py`) and a multipage Streamlit dashboard (`app.py` + `pages/`) sharing one SQLite database (`data/finanzas.db`, created on first run, gitignored — never commit it).

### Commands (run from the project folder)

```bash
python -m venv venv && source venv/bin/activate   # or venv\Scripts\Activate.ps1 on Windows
pip install -r requirements.txt                    # matplotlib, streamlit(+auth in -web), pandas, plotly, openpyxl, fpdf2
pip install -r requirements-dev.txt                 # adds pytest

python main.py                                      # console menu
streamlit run app.py                                 # web dashboard (finanzas-app-web needs .streamlit/secrets.toml first — see its README)

pytest                                               # full suite
pytest tests/test_models.py                          # single file
pytest tests/test_models.py::test_agregar_transaccion # single test
```

CI runs `pytest` on every push/PR via `.github/workflows/tests.yml`.

To verify a Streamlit page beyond `pytest` (no browser available in this environment), use `streamlit.testing.v1.AppTest`: `AppTest.from_file("pages/2_Gastos.py").run(timeout=30)`, then inspect `.exception`, `.metric`, `.dataframe`, etc. This is how every page in this repo was actually verified — plain `python -m py_compile` only catches syntax errors, not runtime/widget-wiring bugs.

### Architecture notes

- `transactions` is the only table: `fecha` (TEXT, `YYYY-MM-DD`), `tipo` (`ingreso`|`gasto`, CHECK-constrained), `monto` (REAL, must be > 0), `categoria`, `descripcion` (nullable).
- All business logic lives in `models.py` (CRUD + filters: `mes`, `categoria`, `tipo`, `desde`/`hasta`) and `reports.py` (aggregations: `resumen_mensual`, `resumen_por_categoria`, `subtotales_por_categoria`, `balance_total`, `mes_anterior`, all built on the base helpers `resumen_de_transacciones`/`subtotales_por_categoria`). `main.py` and the `pages/*.py` scripts are thin presentation layers over these — extend the shared modules rather than duplicating aggregation/validation logic in a page.
- `db.py` is a package (`db/__init__.py` re-exports `db/conexion.py`) so `import db; db.init_db()` still works. Tests monkeypatch `db.conexion.DB_DIR`/`DB_PATH` (not the `db` package) — see `tests/conftest.py` — because `get_connection()`/`init_db()` read module globals from `conexion.py`'s own namespace, not the re-exporting package's.
- Dashboard pages don't cache query results (`models.listar_transacciones()` is called fresh every rerun) — there is no `st.cache_data` to invalidate after a write.
- `utils/graficas.py` builds Plotly figures; `utils/estilos.py` injects shared CSS (dark theme cards) and `chips_subtotales_categoria()`; `utils/exportar.py` builds `.xlsx`/PDF reports. Chart/category colors follow a **fixed categorical order calibrated for the dark theme** (not the same hex as a light theme with inverted background) — blue/orange are reserved for the ingreso/gasto identity everywhere; category breakdowns use the rest of the palette and fold overflow into a gray "Otros" bucket (`agrupar_top_categorias`/`colores_por_categoria`, both public, reused across Gastos/Ingresos/Reportes).
- `utils/exportar.py`'s PDF generation sanitizes all text through Latin-1 (`_texto_pdf`) — FPDF's core Helvetica font can't encode characters like em dashes or emoji, and `descripcion` is free text a user can type anything into. Don't remove that sanitization.
- The dev server must be **restarted** (not just have the browser refreshed) after editing any module already imported by a running `streamlit run` process — Python caches the old module in `sys.modules`; Streamlit's autoreload doesn't reliably invalidate it in this environment.

### finanzas-app-web specifics

- `utils/auth.py` gates every page (`requerir_login()` called right after `aplicar_estilos()`, before any DB query) using Streamlit's native `st.login()`/`st.user` (OIDC, requires `streamlit[auth]`/Authlib). `st.user.is_logged_in` **raises `AttributeError`** (not `False`) if `secrets.toml` has no `[auth]` section — `requerir_login()` catches that and shows a setup message instead of crashing.
- OIDC login alone only proves identity, not authorization — `requerir_login()` additionally checks `st.user.email` against `[access] allowed_emails` in `secrets.toml`. Without that check, any account from the configured provider (Google/Microsoft/Okta/...) could log in.
- `.streamlit/secrets.toml` (real credentials) is gitignored; only `.streamlit/secrets.toml.example` (placeholders) is committed. See that project's README "Autenticación" section for setup steps.
- **Visually diverged from `finanzas-app`** (2026-07-26): uses `streamlit-extras`' `style_metric_cards()` for KPI cards (called once in `aplicar_estilos()`) instead of hand-written CSS for `stMetric`, and `st.header(..., divider="...")` per page instead of `st.title()` — deliberately *not* `streamlit_extras.colored_header`/`tagger_component`, both deprecated in the installed version in favor of native `st.header(divider=...)`/`st.badge`. Check a library function's own docstring for a deprecation notice before using it — this version of streamlit-extras has several.
- `AppTest` can't simulate a real OIDC login (no public API for it), so by default every page test just re-verifies the pre-login gate. To actually exercise a page's content past `requerir_login()`, monkeypatch the module-level function backing `st.user` **before** constructing `AppTest`: `import streamlit.user_info as ui; ui._get_user_info = lambda: {"is_logged_in": True, "email": "<one of allowed_emails>"}`. This is undocumented/internal (relies on `UserInfoProxy` calling `_get_user_info()` as a same-module global at call time), but it's the only way to test post-login rendering.

### finanzas-importador specifics

- Converts a bank statement PDF (`importador/extraccion.py` uses `pdfplumber`) into a `.csv` matching finanzas-app-web's schema, via a per-bank adapter in `importador/bancos/<banco>.py` (currently only `scotiabank.py`) implementing `parsear(texto: str) -> list[Movimiento]`. Adapters are deterministic (regex-based) by design — no LLM in the loop, so bank statement contents never leave the machine.
- `tipo` (ingreso/gasto) is derived from the **running balance delta** between consecutive transaction lines, not from guessing which PDF column (Depósito/Retiro) a number came from — more robust against text-extraction column ambiguity. Each row's `saldo_valido` flag catches a mismatch between the parsed amount and that delta, surfaced as ⚠️ in the review UI.
- `importador/categorizador.py` suggests `categoria`/`incluir_sugerido` from keywords in the concept — rule order matters (first match wins; see the comment on why `NOMINA` must be checked before the generic `TRANSF` rules). Categories in `CATEGORIAS_NO_GASTO` (`Pago de tarjeta`, `Transferencia`, `Inversión`) default to excluded: a bank statement's raw retiros include things like paying off your own credit card, which is not a new expense (the expense was already counted when the card was charged) — importing it as `gasto` double-counts.
- Never commit anything derived from a real bank statement — `.gitignore` blocks `*.pdf`/`*.csv` outright. Tests use hand-fabricated data in `tests/fixtures/texto_sintetico.py`, including a full round-trip test that generates a real synthetic PDF with `fpdf2` (already a familiar dependency from finanzas-app's PDF export) to exercise `pdfplumber` extraction, not just the regex layer.

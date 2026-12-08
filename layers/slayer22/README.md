# SLayer 2.2 layer (separate entry from `layers/slayer`, which is SLayer 1.7.0)

SLayer 2.0 broke the 1.x query format (result keys, relationship paths, name resolution), so 2.2
is scored as its own layer with attempts written from scratch, not ported from 1.7.0.

## Setup

SLayer 2.2 pins `duckdb<2.0`, and `data/tpch.duckdb` is written by DuckDB 2.x, so the layer reads a
v1.4-format copy at `data/v14/tpch.duckdb`. The file name matters: the OSSIE sources say
`tpch.main.<table>`, and DuckDB names the catalog after the file.

```bash
uv venv .slayer-venv --python 3.12
VIRTUAL_ENV=.slayer-venv uv pip install "motley-slayer[duckdb] @ git+https://github.com/MotleyAI/slayer@v2.2.0"
# v1.4 copy: scripts/make_duckdb_v14.py with dst = data/v14/tpch.duckdb
export SLAYER_STORAGE=$PWD/layers/slayer22/storage
.slayer-venv/bin/slayer datasources create "duckdb:///$PWD/data/v14/tpch.duckdb" --name tpch -y
.slayer-venv/bin/slayer import-osi model/tpch.ossie.yaml --datasource tpch   # 1 stored, 0 refused
uv run python scripts/run_attempts.py slayer22 --blind
```

In 2.2 the OSSIE metrics are model-scoped metrics of semantic model `tpch`, referenced by bare name
(`revenue`, `line_count`, ...); datasets carry no metrics of their own.

## How the attempts were written

Blind: one author agent per batch of ten questions got the question spec (question, interpretation,
columns, order rule; not the ground-truth SQL), the shared model, the SLayer 2.2 docs and a query
tool, and no access to ground truth, other layers' attempts or results. Each attempt records
`strict: false` with a reason when the answer needs a workaround or relies on a property of this
data (same definition as the 1.7.0 strict count).

## Reference: 1.7.0 queries run unchanged on 2.2.0

`reference/v17_queries_on_v22.json`: the 1.7.0 attempts sent as-is to 2.2.0, with result columns
looked up tolerantly (2.x drops the model prefix from metric keys). 46/75. The 29 failures:
21 ambiguous relationship paths (2.x no longer prefers the direct lineitem→part / lineitem→supplier
join), 4 renamed stage columns (`orders__orders_to_customer__market_segment`), and 4 wrong values
(B30, B42, B49, B68) where a stage column named like a model metric (`revenue`, `order_count`) is
now read as the model metric, silently recomputed over all data.

## Result (8 Dec 2026)

**75/75 under the harness rules, 71/75 strict after independent review** (authors' own flags: 72). Every attempt was written blind and matched
ground truth the first time it was scored. Authors flagged three answers as non-strict:

- **B17 and B65:** the model declares no part key. A part is identified by declared fields
  (`part_name` + `brand`, or more), which are unique in this data only.
- **B73:** a quartile pair with no customers would be missing instead of 0. All 16 pairs have
  customers in this data.

Compared with 1.7.0's strict 65/75, the seven tie-break caveats (B16, B30, B31, B48, B51, B62, B67)
are expressed exactly in 2.2. Metric expressions take `ROW_NUMBER()` / `NTILE()` /
`SUM() OVER (... ORDER BY x DESC, key ASC)`, so the stated tie-break is written into the query.
B51 and B62 no longer need the "rank as a day offset for `cumsum`" trick.

Independent review (two reviewers, blind to these notes and to the 1.7.0 write-up):

- **B68, not strict, missed by its author.** Cohorts are filtered `first_order_year < 1996` with no
  lower bound. That equals 1992..1995 only because no order predates 1992. Adding `>= 1992` would
  fix it.
- **B70, borderline, counted strict.** `a < b` is applied after the per-manufacturer counts, as a
  having filter on `max()`. One could call this a workaround, which would make 70/75.
- **Window functions are documented.** `ROW_NUMBER` / `NTILE` / `LAG` / `SUM() OVER` in query
  expressions are a documented 2.2 query-API feature (docs/concepts/expressions.md, "SQL window
  functions (`OVER`)"), not a raw-SQL pass-through.
- **No violations.** No member-rule or interface violations in any of the 75.
- **Benign reliance (as in 1.7):** every order having a line (B15, B45, B53, B70). B12's stage join
  is a LEFT join where the reference uses an inner join; they agree because every brass type sold
  in 1997.

2.2 behaviours the authors had to work around:

- **Ambiguous paths:** a dataset reachable two ways (lineitem→part, lineitem→supplier) has to be
  spelled as a relationship path.
- **Alias named like a model metric:** an alias such as `revenue` hides the model metric from
  other expressions in the same query.
- **Aliases inside expressions:** a metric cannot reference another metric's alias, so
  expressions are repeated inline.
- **B68, possible bugs:**
  - `first(revenue)` next to an aggregate-based time dimension raises an AttributeError
    (`FieldSqlKey` has no `model`).
  - A filter on a time-dimension alias does not resolve.

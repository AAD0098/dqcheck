# dqcheck

Fast data-quality checks for CSV and Excel files. Get a readable report and CI-friendly exit codes, with one command and no config.

## Install

```bash
pip install dqcheck            # CSV
pip install "dqcheck[excel]"   # + Excel support
```

From source: `pip install -e ".[dev]"`

## Usage

```bash
dqcheck sales.csv --key order_id
dqcheck data.xlsx --max-null-pct 10 --fail-on warn --output report.md
```

Example output:

| Severity | Check | Column | Details |
|---|---|---|---|
| error | key_duplicate | order_id | 4 row(s) share a non-unique key. |
| warn | high_nulls | email | 34.2% null (limit 20%). |
| warn | outliers | amount | 2 extreme outlier(s) outside [-120, 940]. |
| info | numeric_as_text | zip | Looks numeric but is stored as text. |

## Checks

- Empty dataset, fully duplicated rows
- Key columns: missing, null, or non-unique
- Null percentage per column, entirely-null columns
- Constant columns
- Leading/trailing whitespace, mixed types, numbers stored as text
- Numeric outliers (IQR method)

## Use in CI

`--fail-on error` (default) or `--fail-on warn` returns exit code 1, so you can gate pipelines on data quality.

```yaml
- run: dqcheck data/orders.csv --key order_id --fail-on warn
```

## Python API

```python
import pandas as pd
from dqcheck import check_dataframe, to_markdown

df = pd.read_csv("sales.csv")
issues = check_dataframe(df, key=["order_id"])
print(to_markdown(df, issues, "sales.csv"))
```

## Roadmap

- [ ] SQL Server / Postgres table checks
- [ ] Custom rules via YAML
- [ ] HTML report
- [ ] Schema drift detection between two files

Contributions welcome. Open an issue or PR.

## License

MIT

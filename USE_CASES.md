# Six data checks before a dashboard refresh

[Open the interactive examples](https://namrathalearning0210.github.io/dqcheck/) or copy the synthetic CSV blocks below. Install from the repository root with `python -m pip install -e .`. Save each block under its indicated filename, then run the command from the same directory. Each original exits with 1 under `--fail-on warn`. Each corrected version exits with 0. Corrections assume verified source records.

## Sales orders

Two sales have different amounts but the same order number. Check the source before assigning the second sale its correct ID.

Expected finding: `key_duplicate`.

**orders.csv**

```csv
order_id,region,amount
1001,North,120
1002,South,70
1002,South,90
1003,West,50
```

`dqcheck orders.csv --key order_id --fail-on warn`

**orders_fixed.csv**

```csv
order_id,region,amount
1001,North,120
1002,South,70
1004,South,90
1003,West,50
```

`dqcheck orders_fixed.csv --key order_id --fail-on warn`

## Budget planning

A planning import expects one budget per team per month. Confirm which team owns the second April allocation.

Expected finding: `key_duplicate`.

**budget.csv**

```csv
month,team,budget
Apr,Ops,800
Apr,Ops,500
May,Sales,900
May,Ops,700
```

`dqcheck budget.csv --key month,team --fail-on warn`

**budget_fixed.csv**

```csv
month,team,budget
Apr,Ops,800
Apr,Sales,500
May,Sales,900
May,Ops,700
```

`dqcheck budget_fixed.csv --key month,team --fail-on warn`

## Supplier quality

A missing lot number prevents traceability. Recover the ID from the inspection register.

Expected finding: `key_null`.

**lots.csv**

```csv
lot,defects
A21,1
,2
A23,0
```

`dqcheck lots.csv --key lot --fail-on warn`

**lots_fixed.csv**

```csv
lot,defects
A21,1
A22,2
A23,0
```

`dqcheck lots_fixed.csv --key lot --fail-on warn`

## Delivery tracking

One of four delivery dates is missing. Check whether it is still in transit before filling the date.

Expected finding: `high_nulls`.

**dispatch.csv**

```csv
shipment,delivered
101,2026-01-01
102,
103,2026-01-03
104,2026-01-04
```

`dqcheck dispatch.csv --key shipment --fail-on warn`

**dispatch_fixed.csv**

```csv
shipment,delivered
101,2026-01-01
102,2026-01-02
103,2026-01-03
104,2026-01-04
```

`dqcheck dispatch_fixed.csv --key shipment --fail-on warn`

## Product catalogue

A renamed identifier breaks the import contract. Verify the mapping and restore the required header.

Expected finding: `key_missing`.

**catalog.csv**

```csv
code,price
P1,30
P2,35
P3,42
```

`dqcheck catalog.csv --key sku --fail-on warn`

**catalog_fixed.csv**

```csv
sku,price
P1,30
P2,35
P3,42
```

`dqcheck catalog_fixed.csv --key sku --fail-on warn`

## Inventory

The quantity export is empty for every item. Re-export stock balances instead of assuming zero.

Expected finding: `all_null`.

**stock.csv**

```csv
sku,quantity
X1,
X2,
X3,
```

`dqcheck stock.csv --key sku --fail-on warn`

**stock_fixed.csv**

```csv
sku,quantity
X1,10
X2,14
X3,8
```

`dqcheck stock_fixed.csv --key sku --fail-on warn`

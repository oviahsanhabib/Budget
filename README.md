# Budget (EveryDollar style) - Home Assistant add-on repository

Zero-based monthly budget and expense tracker for Home Assistant, stored in MariaDB.

## Install
1. Install and configure the **MariaDB** add-on with a `budget` database and a `budget` user.
2. Home Assistant: Settings -> Add-ons -> Add-on Store -> ⋮ (top right) -> **Repositories**.
3. Add `https://github.com/oviahsanhabib/Budget` and click Add.
4. Reload the store, open **Budget (EveryDollar style)**, click **Install**.
5. In Configuration set `db_password` (the `budget` MariaDB user's password), Save, **Start**, enable **Show in sidebar**.

## Update
Bump `version` in `everydollar/config.yaml` and push. Home Assistant shows an Update button.

Tables and default categories are created on first start (see `everydollar/schema.sql`).

## Features
Monthly zero-based plan with pace card, collapsible groups, transaction edit, recurring items, reports (planned vs actual, 12-month category history), CSV import with duplicate detection, CSV export.

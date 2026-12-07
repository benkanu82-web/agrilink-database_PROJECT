# AgriLink Sierra Leone - PostgreSQL Database (Database Systems project)

Backend database for the OOP 1 application (Python + PyQt6) of the same group. AgriLink connects farmers directly to larger buyers.
Platform: **PostgreSQL**, managed with pgAdmin 4.

## What is in this repository
| File / folder | Content |
|---|---|
| `physical_model.drawio` (editable draw.io file), `physical_model.png` | Physical model (13 tables) |
| `00_create_database.sql` | Creates the empty `AgriLink` database |
| `01_schema.sql` | Creates the database tables (13 tables, keys, CHECK constraints) |
| `02_indexes.sql` | 24 indexes |
| `03_views.sql` | 11 views |
| `04_triggers.sql` | 7 trigger functions (18 triggers) |
| `05_stored_procedures.sql` | 6 stored procedures + 3 functions |
| `06_sample_data.sql` | Sample data (invented, Sierra Leone) |
| `07_demo_queries.sql` | SQL queries used in the project and presentation |
| `08_database_tests.sql` | 21 automatic database tests (rolled back afterwards) |
| `database_test_results.txt` | Saved output of the tests: 21 passed, 0 failed |

## Setup
1. Install PostgreSQL and pgAdmin 4.
2. Create an empty database named `AgriLink` (pgAdmin: right-click Databases > Create, or run `00_create_database.sql`).
3. Open the Query Tool on `AgriLink` and run, in order (open file, press F5): `01` to `05`, then `06_sample_data.sql`.
4. Run `08_database_tests.sql` and read the **Messages** tab. It should end with `RESULT: 21 passed, 0 failed`.
5. Run queries from `07_demo_queries.sql` one at a time.

Scripts 01 to 05 can be run many times safely: they never delete data.

## Main features
* 13 tables in Third Normal Form: farmers, buyers, agents, users, crops, listings, yield_records, plantings, orders, reviews, price_history, alerts, sms_messages.
* Primary and foreign keys, 23 CHECK constraints (Sierra Leone phone format, positive prices and quantities, fixed status lists).
* Views for reports (market summary, farmer trust band, order summary, harvest planner, loss summary ...).
* Triggers: stock validation, order status rules, stock restored on cancel, price history, rating rules, `updated_at`.
* Stored procedure `agri_place_order`: locks the listing, checks stock, inserts the order and reduces stock in one transaction.
* Transactions: BEGIN / COMMIT / ROLLBACK / SAVEPOINT demos in `07_demo_queries.sql`.

## How it supports the OOP 1 application
The Python application connects with `psycopg` using `DATABASE_URL` from a `.env` file (not published). At start-up it runs scripts 01 to 05.
Every form saves to these tables through a repository class; orders call `CALL agri_place_order(...)` and `CALL agri_update_order_status(...)`;
the agent's "DB reports" tab reads the views and functions. Rules are enforced both in Python and in the database.

## Licence
MIT - see `LICENSE`.



|NAMES|                 |IDNUMBER|
Eng zeyad mohamed elgabry 905005887
LENNARD BEN KANU        905005868
Kerry R A Davies.       905005923

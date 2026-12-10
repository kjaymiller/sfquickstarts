author: Jay Miller
id: getting-started-with-snowflake-on-fly-sprites
language: en
summary: Create a persistent Fly.io Sprite, connect it to Snowflake with Python, build and query a demo table, and save the environment with a checkpoint.
categories: snowflake-site:taxonomy/solution-center/certification/quickstart, snowflake-site:taxonomy/product/data-engineering, snowflake-site:taxonomy/snowflake-feature/connectors
environments: web
status: Published
feedback link: https://github.com/Snowflake-Labs/sfguides/issues
open in snowflake: https://app.snowflake.com

# Getting Started with Snowflake on Fly.io Sprites

## Overview

Fly.io Sprites are persistent, hardware-isolated Linux environments for developers and agents. You can install packages, create files, and run code in a Sprite, then return later to find the filesystem exactly as you left it.

In this guide, you will create a Sprite, install the Snowflake Connector for Python, and run a small data application. The application creates a table in Snowflake, inserts sample rows, runs an aggregate query, and writes the results to a JSON file. You will then checkpoint the Sprite so its working environment is saved.

Duration: 20

### Prerequisites

- Basic familiarity with Python and SQL
- Permission to use or create a Snowflake warehouse, database, and schema
- A role that can create tables in the demo schema

### What You'll Learn

- How to create and select a Fly.io Sprite
- How to install persistent Python dependencies in a Sprite
- How to connect to Snowflake with environment variables
- How to create, load, and query a Snowflake table from Python
- How to verify persistence and create a checkpoint

### What You'll Need

- A [Fly.io](https://fly.io/) account
- A [Snowflake](https://signup.snowflake.com/) account
- A macOS or Linux terminal
- Your Snowflake account identifier, username, password, and role

This guide uses username and password authentication to keep the example short. If your account requires SSO or MFA, or you are building an unattended workload, use [key-pair authentication](https://docs.snowflake.com/en/user-guide/key-pair-auth) instead.

### What You'll Build

- A persistent Fly.io Sprite named `snowflake-demo`
- A Snowflake table named `SPRITES_DEMO.APP.FRUIT_SALES`
- A Python script that loads the table and writes `fruit_sales_summary.json`
- A Sprite checkpoint containing the installed environment and demo output

## Create a Sprite

Install the Sprites CLI on your local machine:

```bash
curl -fsSL https://sprites.dev/install.sh | sh
```

The installer places the CLI in `~/.local/bin`. If your shell cannot find `sprite`, add that directory to your `PATH` or restart your terminal.

Authenticate with your Fly.io account, then create and select a Sprite:

```bash
sprite login
sprite create --skip-console snowflake-demo
sprite use snowflake-demo
```

Confirm that you can run a command in the Sprite:

```bash
sprite exec -- python3 --version
```

Python is preinstalled in Sprites. Anything you install or create from this point forward is stored on the Sprite's persistent filesystem.

## Prepare Snowflake

Sign in to Snowsight and open a SQL worksheet. The following statements create the demo warehouse, database, and schema. Run them with a role that can create these objects, or substitute your own existing objects.

```sql
USE ROLE SYSADMIN;

CREATE WAREHOUSE IF NOT EXISTS SPRITES_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE;

CREATE DATABASE IF NOT EXISTS SPRITES_DEMO;

CREATE SCHEMA IF NOT EXISTS SPRITES_DEMO.APP;
```

The role used by the Python script needs `USAGE` on the warehouse, database, and schema, plus `CREATE TABLE` on the schema. The example uses `SYSADMIN`; if you use another role, make a note of its name.

Find your Snowflake account identifier. It is the account portion of your Snowflake URL, such as `myorg-myaccount`. Do not include `https://` or `.snowflakecomputing.com` when you use it in the next steps.

## Set Up Python

Open an interactive console in your Sprite:

```bash
sprite console
```

Create a project directory and a Python virtual environment:

```bash
mkdir -p /home/sprite/snowflake-demo
cd /home/sprite/snowflake-demo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install snowflake-connector-python
```

Create the demo script:

```bash
cat > snowflake_demo.py <<'PY'
import json
import os
from decimal import Decimal

import snowflake.connector


REQUIRED_SETTINGS = [
    "SNOWFLAKE_ACCOUNT",
    "SNOWFLAKE_USER",
    "SNOWFLAKE_PASSWORD",
    "SNOWFLAKE_WAREHOUSE",
    "SNOWFLAKE_DATABASE",
    "SNOWFLAKE_SCHEMA",
]

missing = [name for name in REQUIRED_SETTINGS if not os.getenv(name)]
if missing:
    raise SystemExit(f"Missing environment variables: {', '.join(missing)}")

connection = snowflake.connector.connect(
    account=os.environ["SNOWFLAKE_ACCOUNT"],
    user=os.environ["SNOWFLAKE_USER"],
    password=os.environ["SNOWFLAKE_PASSWORD"],
    role=os.getenv("SNOWFLAKE_ROLE", "SYSADMIN"),
    warehouse=os.environ["SNOWFLAKE_WAREHOUSE"],
    database=os.environ["SNOWFLAKE_DATABASE"],
    schema=os.environ["SNOWFLAKE_SCHEMA"],
)

rows = [
    ("apple", 12, 0.50),
    ("banana", 20, 0.25),
    ("apple", 8, 0.50),
    ("banana", 10, 0.25),
]

try:
    cursor = connection.cursor()
    try:
        cursor.execute(
            """
            CREATE OR REPLACE TABLE FRUIT_SALES (
                FRUIT STRING,
                QUANTITY NUMBER,
                UNIT_PRICE NUMBER(10, 2)
            )
            """
        )
        cursor.executemany(
            "INSERT INTO FRUIT_SALES (FRUIT, QUANTITY, UNIT_PRICE) VALUES (%s, %s, %s)",
            rows,
        )
        cursor.execute(
            """
            SELECT
                FRUIT,
                SUM(QUANTITY) AS UNITS_SOLD,
                SUM(QUANTITY * UNIT_PRICE) AS REVENUE
            FROM FRUIT_SALES
            GROUP BY FRUIT
            ORDER BY FRUIT
            """
        )

        columns = [column[0].lower() for column in cursor.description]
        results = []
        for row in cursor.fetchall():
            record = {}
            for column, value in zip(columns, row):
                if isinstance(value, Decimal):
                    value = float(value)
                record[column] = value
            results.append(record)

        output = json.dumps(results, indent=2)
        print(output)
        with open("fruit_sales_summary.json", "w", encoding="utf-8") as output_file:
            output_file.write(output + "\n")
        print("Wrote fruit_sales_summary.json")
    finally:
        cursor.close()
finally:
    connection.close()
PY
```

The script replaces only the `FRUIT_SALES` demo table on each run, so repeated runs produce the same results.

## Run the Query

Set the non-secret connection values in your Sprite console:

```bash
export SNOWFLAKE_ACCOUNT='myorg-myaccount'
export SNOWFLAKE_USER='YOUR_SNOWFLAKE_USERNAME'
export SNOWFLAKE_ROLE='SYSADMIN'
export SNOWFLAKE_WAREHOUSE='SPRITES_WH'
export SNOWFLAKE_DATABASE='SPRITES_DEMO'
export SNOWFLAKE_SCHEMA='APP'
```

Replace the account, username, and role with your own values. Then enter the password without adding it to your shell history:

```bash
read -r -s -p "Snowflake password: " SNOWFLAKE_PASSWORD
echo
export SNOWFLAKE_PASSWORD
```

Run the script:

```bash
python snowflake_demo.py
```

You should see output similar to:

```json
[
  {
    "fruit": "apple",
    "units_sold": 20.0,
    "revenue": 10.0
  },
  {
    "fruit": "banana",
    "units_sold": 30.0,
    "revenue": 7.5
  }
]
Wrote fruit_sales_summary.json
```

The JSON summary is now stored at `/home/sprite/snowflake-demo/fruit_sales_summary.json`. Clear the password from the current shell when you are finished:

```bash
unset SNOWFLAKE_PASSWORD
exit
```

The password is not written to the script or the JSON output. If you open a new console session, you must set the connection variables again before running the script.

## Checkpoint and Verify

From your local terminal, read the output file to confirm that it persisted after the console session ended:

```bash
sprite exec -- cat /home/sprite/snowflake-demo/fruit_sales_summary.json
```

Create a checkpoint of the Sprite's filesystem:

```bash
sprite checkpoint create --comment "Snowflake demo working"
sprite checkpoint list
```

The checkpoint includes the virtual environment, the Python script, and the query output. It does not preserve the password or other values that existed only in the shell's memory.

## Clean Up

If you no longer need the Sprite, destroy it from your local terminal:

```bash
sprite destroy -s snowflake-demo
```

If you created the demo warehouse and database solely for this guide, you can remove them in Snowsight:

```sql
DROP DATABASE IF EXISTS SPRITES_DEMO;
DROP WAREHOUSE IF EXISTS SPRITES_WH;
```

Do not run these statements if you used existing resources that you want to keep.

## Conclusion & Resources

You connected a persistent Fly.io Sprite to Snowflake, created and queried a table with Python, and saved the working environment with a checkpoint. The same pattern can support data scripts, agent tools, and other workloads that benefit from a persistent Linux environment.

Keep Snowflake credentials out of source code, HTTP responses, and publicly accessible services. Sprite URLs are private by default; use key-pair authentication or a secret manager for production workloads.

### What You Learned

- How to create and use a Fly.io Sprite
- How to install Python packages that persist across sessions
- How to connect to Snowflake with the Python connector
- How to create, load, and query a table and save the results
- How to checkpoint and clean up a Sprite

### Related Resources

- [Fly.io Sprites Quickstart](https://docs.fly.io/sprites/quickstart)
- [Working with Sprites](https://docs.fly.io/sprites/working-with-sprites)
- [Sprites CLI Reference](https://docs.fly.io/sprites/cli/commands)
- [Snowflake Connector for Python](https://docs.snowflake.com/en/developer-guide/python-connector/python-connector)
- [Snowflake Key-Pair Authentication](https://docs.snowflake.com/en/user-guide/key-pair-auth)
- [Snowflake Guides Contribution Guide](https://github.com/Snowflake-Labs/sfquickstarts)

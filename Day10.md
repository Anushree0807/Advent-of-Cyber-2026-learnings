# Day 10: SQL Injection (Bank of Wareville login)

## Core idea

- SQL injection = user input is pasted into a SQL query without cleaning, so the input can change the query's logic.
- Auth bypass = getting past a login without valid credentials.

## Tool

Login form with a live "Query Preview" panel (shows the query as you type).

## Key terms

- Tautology: a condition that is always true (e.g. `1=1`).
- Comment (`--`): tells the database to ignore the rest of the line.
- Sanitise: clean and check input so it cannot be run as code.
- Parameterised query (prepared statement): input is always data, never SQL.

## Table

| Normal login query | Injected query |
|---|---|
| `WHERE username='mcskidy' AND password='letmein'` | `WHERE username='' OR 1=1 -- ' AND password=''` |
| Returns a row only if both match | `1=1` is always true, so every row matches |

## What I did (conceptual walkthrough)

1. Typed normal input and watched where it landed in the Query Preview.
2. Broke out of the quote to end the username value early.
3. Added `OR 1=1` to make the condition always true.
4. Added `--` to comment out the password check.
5. Logged in to the admin portal without a valid password.

## Fix (defender view)

- Use parameterised queries, so input is treated as data, not run as SQL.
- Validate and sanitise input.
- Remove debug panels that show live queries in production.
- Least privilege on the database account.

## Takeaway

One unescaped quote can turn a login into a database query the attacker controls.  
Parameterised queries stop the whole class of attack, not just this one string.

## Quiz answers

- Vulnerability that lets input change SQL queries: SQL injection
- Defence that treats input as data: parameterised queries (prepared statements)
- The `--` sequence: a SQL comment

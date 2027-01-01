# pgAdmin

A light and fast PostgreSQL client for Windows, by Maharram Mammadov.

> This is an independent program. It is not the official pgAdmin 4 and is not connected with the pgAdmin project (pgadmin.org).

## Install

1. Download [pgAdmin-Setup.exe](pgAdmin-Setup.exe) ("Download raw file").
2. Open it, choose the language of the setup and press "Install". Administrator rights are not needed.
3. If Windows says "Windows protected your PC", press "More info" and then "Run anyway". This appears because the setup has no digital signature.

You need 64-bit Windows 10 or 11. A new version can be installed over an old one, your connections and history stay. Up to version 0.3.0 the program was called QuickPG.

## Choose the language

The program starts in **English**. Press **Language** at the top right, choose English, Azerbaijani or Russian, then close the program and open it again.

![Language menu](screenshots/12-language-menu.png)

| Azərbaycan dili | Русский |
|---|---|
| ![Azerbaijani](screenshots/01-main-window-az.png) | ![Russian](screenshots/01-main-window-ru.png) |

## Main window

![Main window](screenshots/01-main-window.png)

- **On the left** are the servers, databases, tables, views and functions. Double-click a table to see its data, right-click for more commands.
- **At the top right** is the editor where you write SQL. Every query has its own tab, close it with ×.
- **Below it** is the result. Click a column header to sort, type in "Filter" to keep only matching rows. Right-click a row for [more](#work-with-the-rows).
- **At the bottom right** is the owner of the program, Maharram Mammadov. A click opens the [LinkedIn page](https://www.linkedin.com/in/maharram-mammadov-0ab69363/).

| Button | What it does |
|---|---|
| **New connection** | Adds a server |
| **New query** (Ctrl+T) | Opens an empty SQL tab |
| **Open / Save** (Ctrl+O / Ctrl+S) | Opens or saves an SQL file |
| **History** (Ctrl+H) | The queries you ran before |
| **Activity** | [The live state of the server](#watch-the-server-live), the queries running now, [who holds up whom](#who-holds-up-whom), and "Speed…" for [slow queries, indexes and tables](#what-makes-the-database-slow) |
| **Search** (Ctrl+Shift+F) | Finds tables, columns, functions and other objects |
| **AI** (Ctrl+I) | The AI helper |
| **Run** (F5) | Runs everything in the tab, or only the selected text. To run one statement, see [Write and run SQL](#write-and-run-sql) |
| **Plan** (F7) | Shows which step of the statement at the cursor takes the time |
| **Stop** (Shift+F5) | Stops the running query |
| **Load all** | Loads the remaining rows of a large result |
| **Details** (F4) | [All values of one row](#see-one-row-in-full), one below the other |
| **Theme** | Colours and the font size of the editor |
| **Language** | English, Azerbaijani or Russian |

Two more keys are worth knowing: **Ctrl+K** [finds everything](#find-everything-with-ctrlk), **Ctrl+L** [tidies the SQL](#tidy-the-sql).

## Watch the server live

![Live view of a calm server](screenshots/23-live-overview.png)

Press "Activity". The first tab, "General", shows how the server is doing. The curves glide along while the server works. Point at a curve to read the exact values of that moment.

| Part | What it tells |
|---|---|
| **The list at the top** | What needs your attention, the worst first. If all is well, it is one line that says "Good" |
| **What active sessions wait for** | How many sessions are busy, and with what: working, waiting for the disk, waiting for a lock (orange stripes), other |
| **Transactions per second** | How much work the server gets done |
| **Connections** | How many places are taken, and how many there are for ordinary users |
| **Delay of the replica** | How far a replica is behind. With several replicas, the worst one |
| **Waiting sessions** | Who waits for a lock, for how long, and with which query |

When something goes wrong, you see it here first. In this picture somebody changed a price without `COMMIT`, and the queue behind it grows:

![Live view during a lock](screenshots/24-live-incident.png)

"Open the blocking tree" shows the whole queue. "Kill the root…" ends the session that began it, after a [question](#stop-a-session). If there are several queues, the line names the root that holds up the most sessions, and the button ends exactly that one.

![The same in the Night theme](screenshots/24-live-incident-night.png)

**When does the list say something?**

| What | Attention | Critical |
|---|---|---|
| Waiting for a lock | 2 seconds | 5 sessions at once, or one for 60 seconds |
| Connections in use | 80% | 95% |
| Replica behind | 10 seconds, or 1 GB | 60 seconds |
| Replica gone, or a replica that gets nothing | 15 seconds, 60 seconds | |
| A transaction that is open and does nothing | 5 minutes | |
| Cache hit, over 5 minutes | below 90%, with more than 16 MB per second from the disk | |
| Dead rows in a table | 10,000 and twice the number where autovacuum should have started, or 10 million that are a tenth of the table | |
| Age of transaction numbers | 1.5 times the limit of the server (`autovacuum_freeze_max_age`) | 1.2 billion |

**Good to know:**

- The curves are about 2 seconds behind, so that they can move evenly. With a longer refresh interval they are further behind. The list at the top is not delayed.
- A short peak looks a little lower on the curve than it was. The values you see when you point at it are exact.
- The history begins when you open the window and holds 30 minutes at most. The program does not record anything while the window is closed.
- The server is asked once a second, with one light query. While the window is minimised or closed, on "Pause" and while another tab is open, this view asks nothing, and the curve has a gap there.
- If the server does not answer, the window says so after about 5 seconds and shows the time of the last data. It tries again by itself. Only if the login or the SSH connection was refused do you have to press "Refresh".
- The picture stands still and changes once a second if animations are switched off in Windows, over Remote Desktop, or without a graphics card.
- For the sessions of other users you need to be a superuser or a member of `pg_monitor`. Dead rows are only known for the connected database.

## Find a query and stop it

![Search in the active queries](screenshots/25-live-search.png)

"Active queries" and "Blocking tree" have a search box (Ctrl+F). The list follows while you type, and new queries that match appear by themselves. You can write several words, parts of words too: SQL, PID, user, program, table and so on. All of them must match. In the tree the sessions between a match and its root stay visible, in gray.

The server gives only the beginning of a long query (1024 bytes, unless `track_activity_query_size` was changed). The rest cannot be searched.

### Stop a session

![Menu of a session](screenshots/26-session-menu.png)

Right-click a session to copy its SQL or PID, to see it in the blocking tree, to stop its query or to kill the session. Before anything is stopped, the program asks, and "No" is the chosen answer:

![Question before a session is killed](screenshots/27-kill-question.png)

- **Stop the query…** ends only the query that is running. The connection stays.
- **Kill the session…** ends the connection. Changes that have no `COMMIT` yet are rolled back.

You can stop the sessions of your own database user. For others you need the right `pg_signal_backend`, and the sessions of a superuser can only be stopped by a superuser.

## Write and run SQL

![Editor](screenshots/22-editor.png)

A tab can hold several statements, separated by semicolons. The one at the cursor is marked with a colour and a bar at the left.

| Key | What runs |
|---|---|
| **Ctrl+Enter** | Only the marked statement. A click on ▷ does the same |
| **F5** or the "Run" button | Everything in the tab |
| Either of them, with text selected | Only the selected text |

> **Changed in version 0.7.0:** before, Ctrl+Enter did the same as F5 and ran everything. Now it runs only the statement at the cursor. To run the whole tab, press F5.

Comments directly above a statement belong to it. On an empty line between two statements nothing is marked, and Ctrl+Enter runs nothing. In a very large text (over 2,000,000 characters) no statement is marked and Ctrl+Enter is refused with a message: select what you want to run, or press F5.

If a file has mixed or unusual line ends, the program asks before it saves, because all of them become the same.

If a statement has an error, its line gets a red × and the wrong place a wavy line. The band in "Messages" names the line and the statement, and "Go to the error" takes you there.

### Tidy the SQL

![The same statement before and after Ctrl+L](screenshots/31-tidy-sql.png)

Press **Ctrl+L**, or right-click in the editor and choose "Tidy the SQL". It works on the selected text, or on the statement at the cursor. Ctrl+Z brings the old text back.

- Only spaces and line ends change. Names, texts in quotes and comments stay as they are.
- If you want the key words in capitals, as in the picture, tick "Key words in capitals when tidying" in the same menu. It is off at first and is remembered.
- The program compares the text before and after. If the meaning could have changed, it leaves the text alone and says why. The same goes for a quote that is not closed, `psql` commands, `COPY ... FROM stdin` and more than 500,000 characters.
- Commands such as `CREATE FUNCTION` keep their own layout.

### After "Stop"

"Stop" can come too late, or in the middle of a change. The program says what became of the change:

| What you read | What it means |
|---|---|
| **undone** | The server took the change back |
| **stays in the database** | The server had already finished: the change is kept, only the rows were not all read |
| **in the open transaction** | You decide with `COMMIT` or `ROLLBACK` |
| **not known** | The connection was lost while the query ran. Check before you run it again |

If the request to stop does not get through, the next query waits for it, 3 seconds at most. Then a new connection is made; session settings and temporary tables are lost, and the program says so. While a transaction is open the connection is kept, so that nothing is lost: the query goes on waiting until you press "Stop".

## Connect to a server

![New connection](screenshots/03-new-connection.png)

Enter the address of the server, the database, the user and the password. A saved password stays on this computer only, encrypted. For a server with real work on it, tick "Production server". "Label" and "Color" are explained [below](#always-see-which-server-you-are-on). "Read only" makes the server refuse changes from this connection. It protects from mistakes, but a `SET` command can switch it off, so it does not replace the rights of the database user.

### Always see which server you are on

![Labels](screenshots/21-labels.png)

Give each connection a short label (up to 10 characters) and a colour: green, amber or violet. The label stands in the list of servers, on every tab, in the status bar and in the title of the window, and a line of the same colour runs above the editor. Red is kept for production servers: their label is always red with a warning sign, and says "PROD" if you write nothing else.

The program does not guess a label from the name of the server. To add one to a saved connection, right-click it and choose "Edit the connection…".

## Connect through SSH

![SSH tunnel](screenshots/13-ssh-tunnel.png)

Use this when the database cannot be reached directly, only through an SSH server. Tick "Connect through an SSH tunnel" and fill in the right side. On the left, write the server and the port as the SSH server sees them: if the database runs on the SSH server itself, write `localhost`.

| Log in with | What to do |
|---|---|
| **A key file** | Choose your private key in the OpenSSH format. A PuTTY key (.ppk) has to be converted first, PuTTYgen does it with "Export OpenSSH key". If the key has a passphrase, write it in "SSH password". |
| **The SSH agent** | Leave "Key file" empty. The SSH agent of Windows and your usual keys are used. |
| **A password** | Choose "password" in "Log in with". |
| **A code** | If the server also wants a one-time code, a window asks for it when you connect. |

If you leave a password empty, the program asks for it when it is needed. Backup and restore go through the tunnel too.

At the first connection the program shows the fingerprint of the SSH server and asks whether you trust it:

![First connection](screenshots/16-ssh-host-key.png)

Compare it with the fingerprint from the administrator of the server. If it differs or you are not sure, press "No". If the key of a known server changes later, the connection is refused.

The program uses the OpenSSH Client, a part of Windows 10 and 11. If it is missing, install it in Windows Settings > Optional features. An older version (before 8.4) cannot ask for a password or show the fingerprint question inside the program: connect once in a terminal first and use the SSH agent or a key without a passphrase.

**What is saved:** the settings are stored on this computer. When "Save the password" is ticked, the database password and the SSH password are stored too, encrypted by Windows (DPAPI) for your Windows user. The key file is not copied, only its path is stored. One-time codes are never saved. Accepted SSH servers are kept in the program's own list, `%APPDATA%\QuickPG\known_hosts`; the files in your `.ssh` folder are only read.

## Read replicas

![Replica](screenshots/14-replica.png)

A replica is a copy of the primary server that can only be read. The program recognises it: "(replica)" stands after its name in the list, the status bar shows "Replica (read only)", and editing in the table is off.

One connection can hold several servers. Write them with commas, for example `db1.example.com, db2.example.com`, with one port for all or one port for each. "Server type" says which of them to take:

| Server type | Which server is taken |
|---|---|
| **any server** | The first one that answers |
| **primary server** | The one that accepts changes |
| **replica (standby)** | Only a replica |
| **replica if there is one, else primary** | A replica, or the primary when no replica answers |

The status bar shows the server in use. To see how far the replicas are behind, right-click a server and choose "Replication state". Some columns are filled only for a user with the right to see them (a superuser or a member of `pg_monitor`).

![Replication state](screenshots/15-replication-state.png)

What it does not do:

- Queries are **not divided** between the primary and the replicas. All queries of a tab go to the server it is connected to. To work on both, make two connections.
- When the servers change their roles or one of them goes down, the first query may show an error. Run it again: the program then connects again and chooses a server by "Server type".

## Work with the rows

![Menu of the result](screenshots/29-result-menu.png)

Right-click a cell in the result:

| Command | What it does |
|---|---|
| **Copy the row** (Ctrl+C) | Copies the selected rows, ready to paste into Excel |
| **Copy the value** | Copies only this cell, in full |
| **Copy as** | Copies the selected rows as `INSERT` commands, JSON, a Markdown table or CSV |
| **Go to the related row** | Opens the row that this one refers to, for example the customer of an order |
| **Rows that refer to this one** | The other way round, for example all orders of a customer |
| **Details** (F4) | Opens the panel described below |

**Ctrl+A** selects all rows that are loaded.

**Good to know about copying:**

- You get what you see: also changes that you have not written yet. If the server has more rows than are loaded, the status bar says so.
- At most 64 MB can be copied with "Copy as". For more use "Export".
- In an `INSERT`, columns that the server computes are left out, and the status bar says how many. If the query reads more than one table, `table_name` stands in place of the name: put in the right one.
- Cells of a new row that you have not filled in are written as `DEFAULT` in `INSERT` and Markdown. JSON leaves them out, in CSV they are empty.

**Good to know about related rows:**

- They need a foreign key in the database, and its columns have to be in the result.
- The rows open in a new tab. Your result, and changes that are not written, stay where they are.
- This only reads, so there is no question on a production server either.
- If a way is not possible, it is gray and the reason stands beside it. This happens, for example, when the query may read the same table twice: then it is not certain which row is meant.
- If another server answers now than the one the rows came from, the query is not run and the program says so.

### See one row in full

![Details of a row](screenshots/28-row-details.png)

Press **F4** or the button "Details". All columns of the row are listed one below the other, and the selected value is shown in full under them. This helps with wide tables, long texts and JSON.

- The arrows go to the previous and the next row. **Esc** goes back to the table.
- "Readable JSON" sets JSON out line by line. Only the layout changes, and "Copy" then takes it as it is shown.
- `NULL` and an empty text are told apart.
- Of a very long value only the beginning is shown (200 KB). "Copy" always takes all of it.
- The panel only shows. To change a value, double-click its cell in the table.

## Change data

![Editing](screenshots/04-edit-data.png)

Double-click a cell to change it. The buttons above the result add a row and delete the selected rows. As soon as something is changed, a yellow band under the table says how many rows are not written yet, with the buttons "Undo" and "Write…". Nothing reaches the database until you press "Write…", and before that the program shows the SQL it will run. Changes are written only to the server the rows came from: if the connection has been changed meanwhile, run the query again. **Export** saves the result as a CSV or Excel file.

If a result cannot be edited, **Read only** stands at the right instead of these buttons. Click it (or press F2) to read why, for example because the query joins several tables or the server is a replica.

![Bands under the result](screenshots/17-result-bands.png)

The filter looks only at the rows that are already loaded. If the server has more, an orange band says so, and "Load all" brings the rest.

## Why is my query slow?

![Plan](screenshots/05-plan.png)

"Plan" splits the query into steps. The steps that take the most time are coloured yellow, orange or red. Note: a `SELECT` is really run to measure it.

### Or does it wait for somebody else?

![A query that waits for a lock](screenshots/18-waiting-query.png)

Often a query is slow because another session holds a lock. When your query has been waiting for a lock for about two seconds, a strip appears above the result:

- **who** is in front of it, and who is at the root of the chain,
- **how the time was spent**: waiting for a lock, waiting for the disk, working. When the query ends, the strip says how long it would have taken without the lock. These times are approximate, the program checks once a second. If a part of the time could not be measured, the strip says so and gives no percentages.
- **Blocking tree** shows the whole chain, **Ask AI…** prepares the question for the AI helper.

The strip needs a second connection. It appears if the database is open in the tree or the password is saved. Behind a connection pooler such as PgBouncer it may not appear.

## What makes the database slow?

The window "Speed" looks at one whole database. To open it, right-click a database and choose "Speed: slow queries, indexes, sizes…", press "Speed…" in the window "Activity", or find it with Ctrl+K.

It has three tabs. In each of them you can search (Ctrl+F), sort by a column and right-click a row. Under the list the selected row is explained in plain words. The lists are read when you open a tab; "Refresh" reads them again.

### Slow queries

![Slow queries](screenshots/32-slow-queries.png)

The queries that take the most time of the server come first. A fast query that runs very often can cost more than a slow one, so look at the share, not only at the mean time.

- "Since this window was opened" shows only what ran in the meantime. Open the window, do the slow work in your application, press "Refresh".
- "Show its plan" does not run the query. If values are missing in it (`$1`), this needs PostgreSQL 16 or newer.
- "Ask AI…" puts the query into the [AI helper](#ai-helper). You see the text before it is sent.

**What it needs:** the extension `pg_stat_statements` on the server. If it is missing, the window shows the steps to switch it on. An administrator has to do them, and the server must be restarted. The program installs nothing by itself. The other two tabs work without it. To see the SQL of other users you need the right `pg_read_all_stats`.

### Indexes

![Indexes that may not be needed](screenshots/33-indexes.png)

Every index makes writing slower and takes space. This list shows the ones that may not be needed:

| Reason | What it means |
|---|---|
| **Not used** | Nothing was searched with it since the statistics began |
| **Duplicate** | Another index is exactly the same |
| **Very probably superfluous** | Another index begins with the same columns and can do its work |
| **Maybe needed** | Not used, but it is the only one for a foreign key. Better keep it |
| **Invalid** | Its creation was not finished, queries do not use it |

The program never drops an index. "Write DROP INDEX into the editor" only writes the command, with the command to create the index again in a comment. Running it is up to you. The command belongs to the server the list came from: if the connection leads to another server later, it does not run there. This protection is lost if you save the command to a file and open it again.

Read the notes above the list first. If the statistics are only a few days old, "Not used" means nothing yet. Newer servers often cannot tell how old the statistics are; then the warning stays too. The use on a replica, or by a report that runs once a year, is not visible here either.

### Tables and VACUUM

![Sizes of the tables](screenshots/34-table-sizes.png)

Here you see which tables take the space, how many dead rows they have, and when VACUUM and ANALYZE ran last.

- **VACUUM…** frees the space of deleted and changed rows for new ones. The file itself usually does not get smaller.
- **ANALYZE…** renews the statistics that the server needs for good plans.
- **VACUUM ANALYZE…** does both.

The program asks first and shows the command. While it runs, the table can be read and written, you see how far it is, and you can stop it. Nothing runs by itself. There is no `VACUUM FULL`, because it locks the table.

The buttons are gray on a replica, on a "Read only" connection, while a transaction is open in one of your tabs, and for tables of another owner. The reason stands beside them.

## Who holds up whom

![Blocking tree](screenshots/19-blocking-tree.png)

Press "Activity" and choose the tab "Blocking tree". It shows who waits for whom. In this picture somebody changed a price and has not finished with `COMMIT` (the **root**). An `ALTER TABLE` waits behind it, and everybody who only wants to read the table waits behind that.

- Each row shows how many sessions it **holds up**, the lock it wants, the table and the waiting time. **Your tab** is marked.
- Select a row to see its details and **what can be done**, from the least loss to the most: write to the owner (the message is ready to copy), stop a query, kill a session. "6 → 5 waiting" is the number of waiting sessions before and after. "≈" and "at least" mean an estimate.
- Only the work you saw is stopped, here and in "Active queries". If the session has ended or does something else by now, nothing is done and the program tells you. If a session cannot be recognised for certain, its button is grey and the reason is shown.
- On a replica, a long report can hold up the changes that arrive from the primary. The report is then shown as the root.
- This tab and "Active queries" are refreshed every 2 seconds. Choose another interval or press "Pause" to read in peace.

To see the SQL of other users you need to be a superuser or a member of `pg_monitor`. Without that right some counts are approximate, because the processes of one parallel query cannot be told from separate sessions. To stop their sessions you need the right for it (`pg_signal_backend`).

## When there is an error

![Error](screenshots/06-error.png)

The error is shown in the "Messages" tab, with the number of its line. "Go to the error" or a double-click on the message takes you to the place in the editor. The marks disappear when you change the text. "Ask AI…" prepares the query and the error for the AI helper.

## AI helper

![AI helper](screenshots/07-ai-helper.png)

Write your question in plain words, the program adds the names of the tables and columns.

- **With the browser:** press "Copy and open the browser", press Ctrl+V on the site, copy the answer and press "Take SQL from clipboard".
- **With the Claude API:** send it directly with your own key (its use is paid).

Only the text you see in the window is sent. SQL written by the AI never runs by itself, you read it first.

If your query waited for a lock, "Make the query faster" also tells the AI how long it waited and shows the chain, so that it does not suggest an index where a lock is the reason:

![AI helper with the waits](screenshots/20-ai-waits.png)

User names, addresses and the keys of advisory locks are not in the chain. The SQL of other sessions is added only if you tick it; it is off every time. Its values and the names of roles are left out, but the keys of advisory locks are then added. Your own query is sent as it is, so look at the text before you send it.

## Find everything with Ctrl+K

![Search with Ctrl+K](screenshots/30-search-everything.png)

Press **Ctrl+K** and type a few letters. Tables, views, functions, open tabs, servers, commands and the queries you ran are in one list. The first letters of the words are enough: "ol" finds `order_lines`. What you opened lately comes first.

| Key | What it does |
|---|---|
| **↑ ↓** | Choose |
| **Enter** | Open |
| **Ctrl+Enter** | Show the SQL code of a table, view or function |
| **Esc** | Close |

Nothing in this list runs a query. A table opens as a ready `SELECT` in a new tab: press F5 to run it. Tables are found in the database of the current tab. If it is not open yet, the line at the bottom tells you to open it at the left first.

## Search and history

![Search](screenshots/08-search.png)

"Search" (Ctrl+Shift+F) looks deeper than Ctrl+K: also at columns, indexes and the code of functions. A part of the name is enough. "SQL code" opens the code of the selected object, "View data" opens the rows of a table.

![History](screenshots/09-history.png)

The queries you ran stay here, "Open in a new tab" brings one back.

## Protection on production servers

![Production server](screenshots/10-production-server.png)

A connection marked as production has a red label in the list, on its tabs and in the status bar, a thick red line above the editor and a light red editor. The program asks before every statement that changes the database. An `UPDATE` or `DELETE` without `WHERE` gives a warning on every server:

![Safety question](screenshots/11-safety-question.png)

`EXPLAIN ANALYZE` of a change asks too, because it really makes the change. What the program cannot see are changes made inside a function: `SELECT my_function()` runs without a question.

## Themes

![Theme menu](screenshots/02-theme-menu.png)

"Automatic" follows the light or dark mode of Windows.

| | |
|---|---|
| **Light** ![Light](screenshots/theme-1-light.png) | **Paper** ![Paper](screenshots/theme-2-paper.png) |
| **Mint** ![Mint](screenshots/theme-3-mint.png) | **Night** ![Night](screenshots/theme-4-night.png) |
| **Ocean** ![Ocean](screenshots/theme-5-ocean.png) | **Forest** ![Forest](screenshots/theme-6-forest.png) |

## CSV import, backup and restore

Right-click a table to import a CSV file. Everything is written or nothing. If the connection is lost at the very end, the import ends with an error and says that you should look at the table before you try again. Right-click a database to make a backup or to restore one.

---

All data in the pictures is invented. The program uses the libraries and tools of PostgreSQL (libpq, pg_dump, pg_restore, psql); their licences are in the `licenses` folder of the installed program.

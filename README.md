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
- **Below it** is the result. Click a column header to sort, type in "Filter" to keep only matching rows.
- **At the bottom right** is the owner of the program, Maharram Mammadov. A click opens the [LinkedIn page](https://www.linkedin.com/in/maharram-mammadov-0ab69363/).

| Button | What it does |
|---|---|
| **New connection** | Adds a server |
| **New query** (Ctrl+T) | Opens an empty SQL tab |
| **Open / Save** (Ctrl+O / Ctrl+S) | Opens or saves an SQL file |
| **History** (Ctrl+H) | The queries you ran before |
| **Activity** | The queries running on the server now, and [who holds up whom](#who-holds-up-whom) |
| **Search** (Ctrl+Shift+F) | Finds tables, columns, functions and other objects |
| **AI** (Ctrl+I) | The AI helper |
| **Run** (F5) | Runs everything in the tab, or only the selected text. To run one statement, see [Write and run SQL](#write-and-run-sql) |
| **Plan** (F7) | Shows which step of the statement at the cursor takes the time |
| **Stop** (Shift+F5) | Stops the running query |
| **Load all** | Loads the remaining rows of a large result |
| **Theme** | Colours and the font size of the editor |
| **Language** | English, Azerbaijani or Russian |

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

## Who holds up whom

![Blocking tree](screenshots/19-blocking-tree.png)

Press "Activity". "Active queries" lists what runs on the server now, "Blocking tree" shows who waits for whom. In this picture somebody changed a price and has not finished with `COMMIT` (the **root**). An `ALTER TABLE` waits behind it, and everybody who only wants to read the table waits behind that.

- Each row shows how many sessions it **holds up**, the lock it wants, the table and the waiting time. **Your tab** is marked.
- Select a row to see its details and **what can be done**, from the least loss to the most: write to the owner (the message is ready to copy), stop a query, end a connection. "6 → 5 waiting" is the number of waiting sessions before and after. "≈" and "at least" mean an estimate.
- Before anything is stopped, the program asks, and "No" is the chosen answer. Ending a connection undoes its changes that have no `COMMIT` yet.
- Only the work you saw is stopped, here and in "Active queries". If the session has ended or does something else by now, nothing is done and the program tells you. If a session cannot be recognised for certain, its button is grey and the reason is shown.
- On a replica, a long report can hold up the changes that arrive from the primary. The report is then shown as the root.
- The list is refreshed every 2 seconds. Choose another interval or press "Pause" to read in peace.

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

## Search and history

![Search](screenshots/08-search.png)

A part of the name is enough. "SQL code" opens the code of the selected object, "View data" opens the rows of a table.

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

Right-click a table to import a CSV file. Right-click a database to make a backup or to restore one.

---

All data in the pictures is invented. The program uses the libraries and tools of PostgreSQL (libpq, pg_dump, pg_restore, psql); their licences are in the `licenses` folder of the installed program.

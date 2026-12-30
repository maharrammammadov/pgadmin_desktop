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
| **Activity** | The queries running on the server now, and who waits for whom |
| **Search** (Ctrl+Shift+F) | Finds tables, columns, functions and other objects |
| **AI** (Ctrl+I) | The AI helper |
| **Run** (F5) | Runs the query |
| **Plan** (F7) | Shows which step of the query takes the time |
| **Stop** (Shift+F5) | Stops the running query |
| **Load all** | Loads the remaining rows of a large result |
| **Theme** | Colours and the font size of the editor |
| **Language** | English, Azerbaijani or Russian |

## Connect to a server

![New connection](screenshots/03-new-connection.png)

Enter the address of the server, the database, the user and the password. A saved password stays on this computer only, encrypted. For a server with real work on it, tick "Production server". "Read only" makes the server refuse changes from this connection. It protects from mistakes, but a `SET` command can switch it off, so it does not replace the rights of the database user.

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

Double-click a cell to change it. The buttons above the result add a row, delete the selected rows, write the changes and undo them. Nothing reaches the database until you press "Write…", and before that the program shows the SQL it will run. Changes are written only to the server the rows came from: if the connection has been changed meanwhile, run the query again. **Export** saves the result as a CSV or Excel file.

## Why is my query slow?

![Plan](screenshots/05-plan.png)

"Plan" splits the query into steps. The steps that take the most time are coloured yellow, orange or red. Note: a `SELECT` is really run to measure it.

## When there is an error

![Error](screenshots/06-error.png)

The error is shown in the "Messages" tab. "Ask AI…" prepares the query and the error for the AI helper.

## AI helper

![AI helper](screenshots/07-ai-helper.png)

Write your question in plain words, the program adds the names of the tables and columns.

- **With the browser:** press "Copy and open the browser", press Ctrl+V on the site, copy the answer and press "Take SQL from clipboard".
- **With the Claude API:** send it directly with your own key (its use is paid).

Only the text you see in the window is sent. SQL written by the AI never runs by itself, you read it first.

## Search and history

![Search](screenshots/08-search.png)

A part of the name is enough. "SQL code" opens the code of the selected object, "View data" opens the rows of a table.

![History](screenshots/09-history.png)

The queries you ran stay here, "Open in a new tab" brings one back.

## Protection on production servers

![Production server](screenshots/10-production-server.png)

A connection marked as production is shown in red, and the program asks before every statement that changes the database. An `UPDATE` or `DELETE` without `WHERE` gives a warning on every server:

![Safety question](screenshots/11-safety-question.png)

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

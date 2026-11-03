# Roundtable

Sit at a shared coding table without leaving Fahh. Everyone at the table sees every turn as it happens. Asks run one at a time, in order, and each change is committed under the name of whoever asked. Added in v0.7.1.

Open it from the **Roundtable** button on the activity bar, or **Roundtable: Start or Join a Table** in the command palette.

## Start or join
- **Start a table**: type your name and click **Start a table**. The table is made on the server shown (the hosted Roundtable server by default; change it to use your own). The invite link is copied for you to send.
- **Join**: paste someone's invite link (`http://host:4173/ABC12`) and click **Join**.

Fahh remembers your seat, so the next time you open the panel you're back at the same table.

## At the table
- **People** along the top. The star marks whoever started the table.
- **Transcript**: every ask with its live output, plus notes. Your own finished changes have an **Undo**, which queues a turn that reverts that commit.
- **Status line**: `groq is writing index.html · 12s` while an agent works. A Stop button appears for your own turn, or for the table's owner.
- **Composer**:
  - pick the agent;
  - type your request;
  - **Ask** (Enter) queues the work, and **Note** just tells the table without running anything.
  - Providers marked `· key` need your own API key: the key button adds it. Keys stay in the table's memory while you're seated, and are never saved or shown to anyone.
- **Files** tab: the table's shared files, read-only. Refreshes as turns finish.
- **Header buttons**:
  - copy the invite link;
  - **connect your AI agent**: copies one line to paste into Claude Code, Codex or Copilot, and the agent reads the table's guide and joins on its own;
  - open the table in a browser with the same seat;
  - leave.

## Also available
- The Roundtable extension for VS Code, Cursor and Windsurf (`stealth-keqing.roundtable`) does the same from those editors.

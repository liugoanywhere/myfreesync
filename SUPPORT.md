# MyFreeSync — Help & Support

**MyFreeSync** is a native macOS app that keeps two folders in sync. Pick two folders, click
**Analyze** to preview exactly what will change, resolve any conflicts, then click **Sync**.
Nothing is ever touched until you press Sync.

## Features

- **Two-way sync** — additions, edits, and deletions propagate in both directions.
- **Preview before anything changes** — Analyze shows every copy, delete, and conflict first.
- **Per-file conflict resolution** — when a file changed on *both* sides, choose **Keep Left**,
  **Keep Right**, **Keep Both**, or **Skip**, individually or in bulk.
- **Safe by design** — atomic copies, modification-time preservation, per-file error
  isolation, and a saved baseline so deletes and additions are never confused.
- **Private & offline** — no account, no network, no tracking. Everything runs on your Mac.

## Requirements

- macOS 13 (Ventura) or later.

## Quick start

1. Click **New Sync Job** (or the **+** button).
2. Choose a **Left** folder and a **Right** folder.
3. Click **Analyze** to see exactly what will be copied, deleted, or flagged as a conflict.
4. Review the list. If any files changed on both sides, resolve those conflicts.
5. Click **Sync** to apply the changes.

## Conflicts

A *conflict* happens when the same file changed on **both** sides since the last sync.
MyFreeSync never guesses — it asks you to choose:

- **Keep Left** — make the Right copy match the Left.
- **Keep Right** — make the Left copy match the Right.
- **Keep Both** — keep both versions (one is renamed with a date suffix).
- **Skip** — leave both untouched for now; it will resurface next time.

## Permissions

When you pick a folder, macOS grants MyFreeSync access to it — that selection *is* the
permission. The app is sandboxed and only ever touches the two folders you choose. It saves a
small bookmark for each so it can re-open them next launch without asking again.

## FAQ

**Does MyFreeSync delete my files?**
Only when a sync requires it (e.g. a file deleted on one side is deleted on the other), and
never before you press **Sync** and see it listed in Analyze.

**Does it sync automatically in the background?**
No. Sync is manual: Analyze, review, then Sync.

**Does it send my files anywhere?**
No. MyFreeSync makes no network connections. See our [Privacy Policy](./PRIVACY.md).

**Where is my data stored?**
Your job settings and the last-sync baseline live locally in the app's sandbox container.
Your actual files stay exactly where they are.

## Contact

Have a question or found a bug? Open an issue on the project page:

**https://github.com/liugoanywhere/myfreesync/issues**  

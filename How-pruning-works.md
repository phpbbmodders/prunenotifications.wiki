# How pruning works

phpBB already deletes **read** notifications once they are older than **Read Notification Expiration** in **ACP → General → Server configuration → Load settings** (30 days by default). Unread notifications are never deleted, so a member who stops visiting keeps collecting them. On an old, busy board those rows can fill most of the notifications table. This extension deletes them.

## Who counts as dormant

A member is dormant when **both** of these are older than the cutoff:

- their last visit (`user_lastvisit`)
- their registration date (`user_regdate`)

The cutoff is **Dormant after** days before now (730 days, two years, by default; 30 to 36,500 days allowed).

Checking the registration date as well matters for accounts that registered but never logged in: their last visit is 0, so without it they would always count as dormant, even if they joined yesterday. With it, they count only once their registration is older than the cutoff.

Every user type is included: active and inactive members, the guest account and bots. Bots and the guest account rarely have notifications, so in practice this affects members.

## What is deleted and what is kept

Only rows in the notifications table (`phpbb_notifications`) that belong to dormant members are deleted, read or unread.

Nothing else changes:

- accounts stay as they are
- notification settings (UCP → Board preferences → Edit notification options) stay as they are
- topic, forum and bookmark subscriptions stay as they are

A member who comes back starts with an empty notification list and gets new notifications as usual.

Deleted notifications cannot be brought back. Take a database backup before the first prune.

## Prune now

**ACP → Maintenance → Database → Prune notifications** shows how many notifications the table holds and how many belong to dormant members.

**Prune now** asks for confirmation, naming the number and the cutoff date. It then deletes one batch (**Batch size**, 5,000 by default) per page load and moves on to the next batch automatically, showing how many are done and how many are left. Keep the page open until the final message appears. If it is closed part-way, nothing breaks: the next Prune now carries on from where it stopped.

When the last batch is done and **Optimize after pruning** is on, the table is optimized straight away. See [Optimizing the notifications table](Optimizing-the-notifications-table).

## Automatic pruning

With **Prune automatically** on, phpBB cron deletes one batch per run:

- while dormant members' notifications are waiting, every 10 minutes
- once nothing is left, once a day

The first run happens at the next cron run after the setting is saved. phpBB cron runs when someone visits the board, or from a system cron job if the board is set up that way.

Each automatic run deletes at most one batch, so a large backlog is cleared over several hours instead of in one long request. Lower **Batch size** if pruning makes the board slow.

## Admin log entries

| Entry | When |
| --- | --- |
| Altered Prune Notifications settings | the settings were saved |
| Deleted notifications of dormant members | a Prune now run finished, with the number deleted |
| Automatically deleted notifications of dormant members | the cron task cleared a backlog, with the total; one entry per backlog, not one per batch |
| Optimized the notifications table | an optimize finished |
| Could not optimize the notifications table | an optimize failed, with the database's error message (in the error log) |

## Uninstalling

Disabling the extension stops the cron task. **Delete data** removes the extension's settings. Notifications that were already deleted stay deleted.

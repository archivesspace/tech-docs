---
title: Agent dates lost when upgrading to 3.0
description: How to check whether the upgrade from a version before 3.0 lost agent dates, and how to restore them with the restore_agent_dates plugin.
---

Upgrading from a version before 3.0 to 3.0 or later can lose agent dates. This page explains who is affected, how to check, and how to restore the dates with the [restore_agent_dates plugin](https://github.com/archivesspace-plugins/restore_agent_dates), without upgrading ArchivesSpace again.

## The problem

ArchivesSpace 3.0 introduced structured dates for agents. During the upgrade, a database migration (number 143) converts each agent date into a structured date. In databases with more than 1,000 rows in the `date` table (dates of all kinds of records, not only agents), the migration skipped part of the agent dates ([GitHub issue #4458](https://github.com/archivesspace/archivesspace/issues/4458)). This affects dates of existence, use dates of names, and dates of relationships between agents.

The skipped dates are still in the database, but they lost the link to their agent, so they no longer show up anywhere in ArchivesSpace.

Migration 143 first appeared in v3.0.0-RC1, which converted all agent dates and lost none. From v3.0.0-RC2 on, the migration reads the `date` table in batches of 1,000 rows ([the change](https://github.com/archivesspace/archivesspace/commit/0e89dbf77d1966c172680340cbe32314f89c57e8)), and that is what skips dates. Every release from v3.0.0-RC2 up to and including v5.0.0-RC1 has the problem. v3.0.0 was withdrawn and replaced by v3.0.1 because of an unrelated problem with agent contact notes. Both have the same migration 143, so most affected installations were upgraded to v3.0.1 or later, but an upgrade to v3.0.0 lost dates too. The migration is fixed in ArchivesSpace v5.0.0.

## Who is affected

You may be affected if your installation was upgraded from v2.8.1 or earlier to any release from v3.0.0-RC2 up to and including v5.0.0-RC1, including the withdrawn v3.0.0.

You are not affected if any of these applies:

- Your installation started on v3.0.0-RC1 or later.
- You upgraded from v2.8.1 or earlier to v3.0.0-RC1, which lost no dates, or directly to v5.0.0 or later, which include the fix.
- Your `date` table had 1,000 rows or fewer when you upgraded from v2.8.1 or earlier to a release from v3.0.0-RC2 to v5.0.0-RC1.
- Your database had no agent dates (dates of existence, use dates of names, or dates of relationships between agents) before that upgrade.

## Still on v2.8.1 or earlier

Upgrade directly to v5.0.0 or later. It includes the fix for the migration, so no agent dates are lost and there is nothing to restore.

If you have to upgrade to a release before v5.0.0, plan for a cleanup afterwards that takes time, care and attention:

1. Take a database backup right before the upgrade, and keep it. Only this backup still knows which agent each lost date belonged to.
2. After the upgrade, check and restore the dates with the backup and the restore_agent_dates plugin, as described below.

Neither the plugin nor the SQL check can be used before the upgrade. The plugin needs v3.0.0 or later, and on a v2.8.1 database the SQL check counts every agent date as unlinked, because agent dates are still linked through columns it doesn't check.

## How to check

Count the date rows that belong to no record:

```sql
SELECT COUNT(*) FROM date
WHERE accession_id IS NULL AND deaccession_id IS NULL AND archival_object_id IS NULL AND resource_id IS NULL
  AND event_id IS NULL AND digital_object_id IS NULL AND digital_object_component_id IS NULL;
```

A count of 0 means your database is not affected. A count above 0 almost certainly means agent dates were lost.

The plugin's **Count unlinked dates** job gives the same count without SQL access, and lists the dates as a CSV file with their type, label, certainty and values. A label of `existence` or `usage` marks a lost agent date.

## Without a backup from before the upgrade

The dates can only be reattached to their agents with a database backup taken before the upgrade to 3.0. Without one:

- Keep the CSV file of the count job. It documents what was lost and is the starting point for re-entering dates by hand.
- Leave the unlinked dates in the database, don't delete them. They do no harm there, and if a backup turns up later, the plugin can still restore them.

## How to restore the dates

The [restore_agent_dates plugin](https://github.com/archivesspace-plugins/restore_agent_dates) works with ArchivesSpace 3.0.0 and later. It adds a **Restore Agent Dates** background job for system administrators. In outline:

1. Install the plugin and run the job with mode **Count unlinked dates**. It needs no backup and changes nothing.
2. If dates were lost, restore a **database backup taken before the upgrade to 3.0** as a separate database. Only such a backup still knows which agent each lost date belonged to. Add its JDBC URL to `config.rb` as `AppConfig[:restore_agent_dates_dump_db_url]`.
3. Back up your current database.
4. Run the job with mode **Dry run**. It writes nothing, and attaches a report of what would be restored and what would be skipped, and why.
5. Run the job with mode **Restore**. ArchivesSpace can keep running. Keep the attached report.

Some use dates of names and dates of relationships can't be restored automatically, because the agent was edited after the upgrade. The report lists them with everything needed to re-enter them by hand.

The [plugin's README](https://github.com/archivesspace-plugins/restore_agent_dates#readme) has the full instructions, the report format, and the details of what is restored.

---
title: Backup and recovery
description: Steps, commands, and advice for setting up your ArchivesSpace MySQL database and Solr index. Backups will ensure recovery in case of error or failure.
---

## Using the docker configuration package

### Database backups

The [Docker configuration package](/administration/docker) includes a mechanism that performs periodic backups of your MySQL database,
using: [databacker/mysql-backup](https://github.com/databacker/mysql-backup). It is by default configured to perform
a dump every two hours. See [configuration](https://github.com/databacker/mysql-backup/blob/master/docs/configuration.md) for more options.

The automatically created backups are located in the [`backups` directory](/administration/docker/) of the docker configuration package.

#### When using Docker

You can explicitly create a dump of your dockerized database while the docker containers are running using the command on your host system shell:

```shell
docker exec mysql mysqldump -u root -p123456 archivesspace | gzip > /tmp/db.$(date +%F.%H%M%S).sql.gz
```

#### When using Docker Desktop

You can explicitly create a dump of your dockerized database while the docker containers are running using the command on the "Exec" tab of your mysql container:

```shell
docker exec mysql mysqldump -u root -p123456 archivesspace | gzip > /tmp/db.$(date +%F.%H%M%S).sql.gz
```

You can then export the created database dump from the `/tmp` directory of your mysql container using the "Files" tab.

## Managing your own backups

Performing regular backups of your MySQL database is critical. ArchivesSpace stores
all of your records data in the database, so as long as you have backups of your
database then you can always recover from errors and failures.

If you are running MySQL, the `mysqldump` utility can dump the database
schema and data to a file. It's a good idea to run this with the
`--single-transaction` option to avoid locking your database tables
while your backups run. It is also essential to use the `--routines`
flag, which will include functions and stored procedures in the
backup. The `mysqldump` utility is widely used, and there are many tutorials
available. As an example, something like this in your `crontab` would backup your
database twice daily:

```shell
# Dump archivesspace database 6am and 6pm
30 06,18 * * * mysqldump -u as -pas123 archivesspace | gzip > ~/backups/db.$(date +%F.%H%M%S).sql.gz
```

You should store backups in a safe location.

Solr indexes can always be [recreated](/administration/indexes/) from the contents of the
database. For large sites, where recreating the indexes would take too long, it is possible to [backup and restore solr indexes](https://solr.apache.org/guide/solr/latest/deployment-guide/backup-restore.html).
In that case, you also need to backup and restore the files used by the indexers to mark which part of the data is already indexed:

```
docker cp archivesspace:/archivesspace/data/indexer_state /tmp/indexer_state
docker cp archivesspace:/archivesspace/data/indexer_pui_state /tmp/indexer_pui_state
```

## Creating backups of your database using the provided script

ArchivesSpace provides simple scripts for windows and unix-like systems for backing up the database to a `.zip` file.

If you have `mysqldump` installed, provide the `--mysqldump` option. This will read the
database settings from your configuration file and add a dump of your
MySQL database to the resulting `.zip` file. Without it, the `.zip` file only contains
your configuration directory.

```shell
scripts/backup.sh --mysqldump --output ~/backups/backup-yyyymmdd.zip
```

## Recovering from backup

When recovering an ArchivesSpace installation from backup, you will
need to restore your MySQL database.

After restoring your database, it is recommended to [recreate your solr indexes](/administration/indexes/)

### Recovering your database

#### When managing your own MySQL

Recovering your database just requires loading
your `mysqldump` backup into an empty database. If you are using the
`scripts/backup.sh` script (described above), this dump file is named
`mysqldump.sql` in your backup `.zip` file.

To load a MySQL dump file, follow the directions in _Set up your MySQL
database_ to create an empty database with the appropriate
permissions. Then, populate the database from your backup file using
the MySQL client:

```sql
`mysql -uas -p archivesspace < mysqldump.sql`, where
     `as` is the user name
     `archivesspace` is the database name
     `mysqldump.sql` is the mysqldump filename
```

You will be prompted for the password of the user.

#### When running on Docker

If you are using the Docker configuration package to run ArchivesSpace you can restore a database dump onto your `archivesspace` MySQL database with the following command on your host system shell:

```shell
docker exec mysql mysql -uas -pas123 archivesspace < /tmp/db.2025-02-26.164907.sql
```

##### When using Docker Desktop

On docker Desktop, you can import your sql file into the `/tmp/` directory using the "Files" tab of your mysql container. Afterwards, on the "Exec" tab run the command:

```shell
gunzip -c /tmp/db.2026-02-17.155254.sql.gz | mysql -u as -pas123 archivesspace
```

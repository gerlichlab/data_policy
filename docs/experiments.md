# Experiment Folders

Part of the lab [Data Management Policy](../README.md). This document covers how experiment folders are moved into the read-only archive and from there to cold storage under the sequential rolling archive ([Section 4A](../README.md#a-sequential-rolling-archive-general-experiments)). Which folders are due, and when, is in the [Archive Timeline](archive_timeline.md). The steps common to all data types (Storage Explorer, upload, checks, logs, restoring) are in [Cold Storage](cold_storage.md).

## 1. Locations

* `experiments/Experiments_00XX00/`: active experiment folders, and for archived ones a link into the archive.
* `archive/experiments/Experiments_00XX00/`: the read-only archive. Folders are uploaded to cold storage only from here, never directly from `experiments/`.
* Cold storage: `experiments/Experiments_00XX00/` in container `gerlicharchive`.
* `labinfo/Miscellaneous/archive_logs/experiments/Experiments_00XX00/`: the cold storage logs of each parent folder.

Folders are moved one whole parent folder at a time (e.g. `Experiments_004700`, which holds experiments 4700 to 4799). Only the `gerlich_fileadmin` account can write to `archive/` ([Cold Storage, Section 6](cold_storage.md#6-delete-the-local-copy)).

## 2. Read-Only Archive

Twice a year, the parent folders below the read-only cutoff are moved into the archive:

1. Logged in as `gerlich_fileadmin` on Windows, move the parent folder from `experiments\` into `archive\experiments\` by drag and drop in Windows Explorer. Use Windows whenever possible: a Linux `mv` keeps the write permission of the source, so after a Linux `mv` the permissions must be reset for the folder to become read-only.
2. As `gerlich_fileadmin` on the cluster, create a link in the original location, with a relative target ending in `/`:

   ```bash
   cd /groups/gerlich/experiments
   for n in 005900 006000; do   # the parent folders just moved
     if [ -e "Experiments_$n" ] || [ -L "Experiments_$n" ]; then
       echo "skip, already exists: Experiments_$n"
     elif [ ! -d "../archive/experiments/Experiments_$n" ]; then
       echo "skip, not in archive: Experiments_$n"
     else
       ln -s "../archive/experiments/Experiments_$n/" "Experiments_$n"
     fi
   done
   ls -l | grep Experiments_
   ```

   Each new link should read `Experiments_00XX00 -> ../archive/experiments/Experiments_00XX00/`, owned by `gerlich_fileadmin`. Create links on the cluster, not over the network drive from a Mac, which does not create real symlinks.
3. Check that the links open, on the cluster and from a workstation.
4. Update the [Archive Timeline](archive_timeline.md).

## 3. Cold Storage

The steps common to all data types (Storage Explorer, upload, checks, logs, restoring) are in [Cold Storage](cold_storage.md). Data is uploaded to `experiments/Experiments_00XX00/` in container `gerlicharchive`.

1. **Check the folder.** The parent folder is in `archive/experiments/` and is read-only. `ls -l` does not show this, on the cluster or on a Mac: access to `/groups` is set by access rules (ACLs) tied to group membership, and `ls` often shows `rwxrwxrwx` even where writing is denied. Check it from Windows with your own account (not `gerlich_fileadmin`): in Windows Explorer, **Properties** > **Security** of `V:\gerlich\archive\experiments\Experiments_00XX00` should give you no **Write** or **Modify** permission, or run `icacls V:\gerlich\archive\experiments\Experiments_00XX00` in a command prompt. Experiments that must stay on active storage were reported before the step started (see [Archive Timeline, Section 3](archive_timeline.md#3-if-your-experiments-are-affected)).
2. **Upload** `V:\gerlich\archive\experiments\Experiments_00XX00` into `gerlicharchive` > `experiments`, keeping the destination directory `/experiments/` ([Cold Storage, Section 3](cold_storage.md#3-upload)).
3. **Check the upload** ([Cold Storage, Section 4](cold_storage.md#4-check-the-upload)).
4. **Save the logs** in `labinfo/Miscellaneous/archive_logs/experiments/Experiments_00XX00/` ([Cold Storage, Section 5](cold_storage.md#5-keep-the-logs)).
5. **Delete the local copy** as `gerlich_fileadmin`:
   1. copy all the logs saved in step 4 into `archive/experiments/Experiments_00XX00/`, as a marker that this folder has been uploaded. Which logs these are depends on the upload tool ([Cold Storage, Section 5](cold_storage.md#5-keep-the-logs)): three for Storage Explorer, and for AzCopy those of the upload and of the comparison;
   2. delete the experiment folders (e.g. `004700/` to `004799/`) inside it. The parent folder stays, with these logs as its only content, and the link in `experiments/` stays.
6. **Update the [Archive Timeline](archive_timeline.md)**: the status table, the cold storage cutoff in Section 4A of the policy, and the history.

To restore an experiment, give IT the path `gerlicharchive/experiments/Experiments_00XX00/<experiment>/` and ask for it to be restored into `experiments/Experiments_00XX00/<experiment>_recovery/` (e.g. `006544_recovery/`). This folder is in the read-only archive, so the restored data can be read but not changed ([Cold Storage, Section 7](cold_storage.md#7-restoring-data)).

## 4. Contacts

* Data curation: Claudia Blaukopf, Christoph Langer, Valerio Sorichetti
* Cold storage: Valerio Sorichetti (see [Roles and Responsibilities](../README.md#6-roles-and-responsibilities))

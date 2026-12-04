# Cold Storage

Part of the lab [Data Management Policy](../README.md). This document describes the cold storage procedure common to all data types. What is moved, when, and how each type is tracked are in the documents for each type:

| Data | Document | Local source | Cold storage path | Logs (under `labinfo/Miscellaneous/archive_logs/`) |
|---|---|---|---|---|
| Experiment folders | [Experiment Folders](experiments.md) | `archive/experiments/Experiments_00XX00/` | `experiments/Experiments_00XX00/` | `experiments/Experiments_00XX00/` |
| NGS data | [NGS Data](ngs.md#3-cold-storage) | `archive/ngs/<ID>/` (or `ngs/<ID>/` if not archived yet) | `ngs/batch<N>/<ID>/` | `ngs/batch<N>/` |
| Tracing image data | [Tracing Image Data](imaging_data.md#2-protocol) | `imaging_data/batch<N>/<ID>/` | `imaging_data/batch<N>/<ID>/` | `imaging_data/batch<N>/` |

Local paths are under `/groups/gerlich` (`storage.imp.ac.at/groups/gerlich`, or `V:\gerlich` on Windows). Uploads and deletions are done by the cold storage manager (see [Roles and Responsibilities](../README.md#6-roles-and-responsibilities)).

## 1. Where the Data Goes

Cold storage is the container `gerlicharchive` in the Azure storage account `gerlichvbc`, in the archive access tier. Data there cannot be opened or downloaded directly; it has to be restored first (Section 7).

## 2. Choosing the Tool

Two tools upload to cold storage:

* **AzCopy on the CBE.next cluster** for large uploads. It transfers files in parallel, stores a checksum for each file, and can resume an interrupted transfer. VBC guide: [Use AzCopy on CBE](https://docs.vbc.ac.at/data-services/use-azcopy-on-cbe/).
* **Azure Storage Explorer on remote apps** for small uploads and for browsing cold storage.

Both read the data directly from `/groups/gerlich`. Read permission on the local source is enough, so uploads are done with your own account, not with `gerlich_fileadmin`.

### 2.1 Azure Storage Explorer on remote apps

Always use Azure Storage Explorer on the remote desktop servers. Started on your own computer, it copies the data to your computer first and then to cold storage.

1. Log in to [remoteapps.vbc.ac.at](https://remoteapps.vbc.ac.at/) with your institute username and password.
2. Start **Microsoft Azure Storage Explorer** (or open **Full Desktop** and start it from there).
3. The first time, connect your account: **Account Management** (person icon) > **Add an account** > **Subscription**, then sign in with your institute Microsoft 365 account and switch back to Storage Explorer.
4. The container is then listed under **IMBA (`<username>`@imba.oeaw.ac.at)** > **Storage Accounts** > **gerlichvbc** > **Blob Containers** > **gerlicharchive**.

### Sessions and hosts

Remote apps run on a pool of four hosts (e.g. `rd-host-2.vbc.ac.at`, `rd-host-4.vbc.ac.at`). A session lives on one host:

* While a transfer runs, do not log out; just close the window (disconnect). The session stays active for 48 hours after a disconnect. Reconnecting within that time returns to the same session, with the transfer still running, and the 48-hour timer starts again at the next disconnect.
* After 48 hours without reconnecting, or after a logout, the session ends. The next login gets a new session on any of the four hosts, where the logs of the earlier transfer may not be visible (Section 5).

Before starting an upload, note the host the session runs on (e.g. run `hostname` in a command prompt on the Full Desktop) together with the date and the data being uploaded.

### 2.2 AzCopy on CBE.next

AzCopy is installed on all CBE.next nodes; no module is needed. Transfers run on a compute node, never on a login node, and inside `tmux`, so that they keep running when the connection drops.

1. Connect and start a `tmux` session:

   ```bash
   ssh cbe.next
   tmux new -s archive
   ```

2. Inside `tmux`, start an interactive job. Keep `--mem-per-cpu=2G`: with less memory AzCopy is killed on large files.

   ```bash
   salloc --time=04:00:00 --cpus-per-task=16 --mem-per-cpu=2G
   ```

3. On the compute node, write the AzCopy logs to scratch rather than to your home folder (they can be several GB), and set the cold storage address:

   ```bash
   export AZCOPY_LOG_LOCATION=$SCRATCHDIR/azcopy
   export AZCOPY_JOB_PLAN_LOCATION=$SCRATCHDIR/azcopy/plans
   ARCHIVE=https://gerlichvbc.blob.core.windows.net/gerlicharchive
   ```

4. Sign in with `azcopy login`, open <https://login.microsoft.com/device>, enter the code shown, confirm "Azure Storage AzCopy" and sign in with your institute account.

The sign-in is valid only on the node where it was run, for about two hours. A longer transfer pauses and asks to reauthorize: reattach with `tmux attach -t archive`, press Ctrl-C, run `azcopy login` and then `azcopy jobs resume <job ID>`. Interactive jobs end after at most 4 hours; for longer transfers, run AzCopy in a placeholder batch job as described in the VBC guide (Long transfer on a compute node).

To leave the session running, detach from `tmux` (Ctrl-B, then D). When the work is done, `exit` the job and then `tmux`.

## 3. Upload

Start every upload and every deletion in the morning, so that it can be checked before the end of the day. Uploads are done with your own account.

**Folders with many small files.** Uploading and restoring are charged per file as well as per TB, and restoring costs about €440 per million files on top of €35 per TB ([VBC archive costs](https://docs.vbc.ac.at/data-services/azure-archive/#costs)). A folder of many small files is therefore expensive to restore. Pack folders whose files average under about 10 MB into `tar` files of a few GB before the upload, and leave larger files unpacked, so that they can be restored one at a time ([Plan before you upload](https://docs.vbc.ac.at/data-services/azure-archive/#plan-before-you-upload)). As a rule of thumb, consider packing any folder with more than about 100,000 files.

### 3.1 With Storage Explorer

1. In Storage Explorer, open the folder in **gerlicharchive** that will contain the upload (e.g. `experiments/` to create `experiments/Experiments_004700/`; see the table above).
2. Click **Upload** > **Upload Folder** (or **Upload Files**), select the local source and click **Upload**. Keep all other settings unchanged.
3. The progress is shown in the **Activities** panel at the bottom.

### 3.2 With AzCopy

1. Check the local source for symbolic links. AzCopy skips them without reporting it, so nothing should be listed:

   ```bash
   find /groups/gerlich/archive/experiments/Experiments_004700 -type l
   ```

   Use the real path of the data under `archive/`, not a link to it. Empty folders are not uploaded, and a file whose name ends in a dot is uploaded again at every sync; rename such files before the upload.

2. Upload with `azcopy sync`, giving the local folder and the matching folder in cold storage (see the table above). `--put-md5` stores a checksum for each file, which the check in Section 4 needs:

   ```bash
   azcopy sync /groups/gerlich/archive/experiments/Experiments_004700 \
     "$ARCHIVE/experiments/Experiments_004700" --put-md5
   ```

   Never add `--delete-destination=true`: it deletes from cold storage, irreversibly, whatever is no longer in the local folder.

3. Note the job ID from the line `Job <job ID> has started` (also listed by `azcopy jobs list`).

## 4. Check the Upload

Nothing is deleted locally until all of the checks for the tool used hold. Uploading the same data again does not delete anything in cold storage.

### 4.1 Storage Explorer uploads

* The activity ends with a green check mark and "Transfer of '...' to 'gerlicharchive/...' complete". A yellow triangle or a red cross means the transfer needs attention.
* The summary at the end of the AzCopy log (Section 5) shows `Number of File Transfers Failed: 0`, `Number of File Transfers Skipped: 0` and `Final Job Status: Completed`.
* `Total Number of Bytes Transferred` matches the size of the local data.
* Large files went up in blocks (several blocks per file in the AzCopy log, not one).

### 4.2 AzCopy uploads

* The summary printed at the end of the upload shows `Final Job Status: Completed`. With `CompletedWithErrors`, list the failed files with `azcopy jobs show <job ID> --with-status=Failed`, run `azcopy jobs resume <job ID>`, and check again.
* `Total Number of Bytes Transferred` matches the size of the local data.
* A comparison of every file with its stored checksum finds no difference. This changes nothing and reads every local file once:

  ```bash
  azcopy sync /groups/gerlich/archive/experiments/Experiments_004700 \
    "$ARCHIVE/experiments/Experiments_004700" --compare-hash=MD5 --dry-run
  ```

  If everything matches, no file is listed, only a few `INFO` lines (one of them saying that hash storage operations failed, which does not affect the comparison). A missing or different file is listed on a line starting with `DRYRUN: copy`: run the upload again, then repeat the comparison.

## 5. Keep the Logs

Copy the logs of each upload into the log folder of the data type (see the table above).

### 5.1 Storage Explorer uploads

Copy, through remote apps:

* the Storage Explorer activity log, in the session's log folder under `%APPDATA%\StorageExplorer` (**Help** > **Open Logs Directory**; the folder appears once the job is finished): `<date>_activity-log_<n>.log`;
* the AzCopy log of each job from `%USERPROFILE%\.azcopy\`: `<job ID>.log` (large, up to several GB) and `<job ID>-scanning.log` (small).

These logs are stored locally on the remote apps host where the upload ran, not in your profile. Copy them from the same session, reconnecting within 48 hours of the last disconnect (Section 2). If the session has ended and the logs are not on the host you land on, ask IT (VBC Service Desk) to retrieve them, giving the host, the date and the cold storage path of the upload.

### 5.2 AzCopy uploads

Copy, on the cluster, the logs of the upload job and of the comparison job (Section 4.2) from `$SCRATCHDIR/azcopy/` (or `~/.azcopy/` if `AZCOPY_LOG_LOCATION` was not set): `<job ID>.log` and `<job ID>-scanning.log`, if present. For example:

```bash
cp $SCRATCHDIR/azcopy/<job ID>*.log \
  /groups/gerlich/labinfo/Miscellaneous/archive_logs/experiments/Experiments_004700/
```

Copy them on the day of the upload: files on scratch are deleted automatically. Once copied, `azcopy jobs clean` removes the logs and job plans from the cluster.

## 6. Delete the Local Copy

Only after the checks in Section 4, and after any further checks required for the data type, delete the local copy.

The `archive/` folders are write-protected: only the `gerlich_fileadmin` account can write to them, so moves into the archive and deletions from it are done with that account. The lab's bioinformaticians have access to it. The account is `gerlich_fileadmin` on the cluster and on Windows, and `gerlich.fileadmin` in FileMaker.

## 7. Restoring Data

To get data back from cold storage, open a ticket with IT, giving the cold storage path (container `gerlicharchive` and the path inside it, as recorded in the register or note for the data type) and the folder to restore it into. A restore takes about a day.

Restored data goes next to where it was, with a `_recovery` suffix:

| Data | Restore into |
|---|---|
| Experiment folders | `experiments/Experiments_00XX00/<experiment>_recovery/` (e.g. `006544_recovery/`). `Experiments_00XX00` is a link into `archive/experiments/`, so the restored data is in the read-only archive: it can be read but not changed. |
| NGS data | `ngs/recovery/` |
| Tracing image data | `imaging_data/<ID>/images_raw_recovery/`, inside the run folder |

When the restored data is no longer needed, it is deleted; it is still in cold storage.

## 8. Contacts

* Cold storage: Valerio Sorichetti (see [Roles and Responsibilities](../README.md#6-roles-and-responsibilities))
* AzCopy on CBE.next: VBC guide [Use AzCopy on CBE](https://docs.vbc.ac.at/data-services/use-azcopy-on-cbe/); problems with the cluster go to the HPC Servicedesk, problems with access to cold storage to the IT Servicedesk

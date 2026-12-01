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

## 2. Setup: Azure Storage Explorer on Remote Apps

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

## 3. Upload

Start every upload and every deletion in the morning, so that it can be checked before the end of the day. Uploads are done with your own account.

1. In Storage Explorer, open the folder in **gerlicharchive** that will contain the upload (e.g. `experiments/` to create `experiments/Experiments_004700/`; see the table above).
2. Click **Upload** > **Upload Folder** (or **Upload Files**), select the local source and click **Upload**. Keep all other settings unchanged.
3. The progress is shown in the **Activities** panel at the bottom.

## 4. Check the Upload

Nothing is deleted locally until all of the following hold:

* The activity ends with a green check mark and "Transfer of '...' to 'gerlicharchive/...' complete". A yellow triangle or a red cross means the transfer needs attention.
* The summary at the end of the AzCopy log (Section 5) shows `Number of File Transfers Failed: 0`, `Number of File Transfers Skipped: 0` and `Final Job Status: Completed`.
* `Total Number of Bytes Transferred` matches the size of the local data.
* Large files went up in blocks (several blocks per file in the AzCopy log, not one).

Uploading the same data again does not delete anything in cold storage.

## 5. Keep the Logs

Copy the logs of each upload, through remote apps, into the log folder of the data type (see the table above):

* the Storage Explorer activity log, in the session's log folder under `%APPDATA%\StorageExplorer` (**Help** > **Open Logs Directory**; the folder appears once the job is finished): `<date>_activity-log_<n>.log`;
* the AzCopy log of each job from `%USERPROFILE%\.azcopy\`: `<job ID>.log` (large, up to several GB) and `<job ID>-scanning.log` (small).

These logs are stored locally on the remote apps host where the upload ran, not in your profile. Copy them from the same session, reconnecting within 48 hours of the last disconnect (Section 2). If the session has ended and the logs are not on the host you land on, ask IT (VBC Service Desk) to retrieve them, giving the host, the date and the cold storage path of the upload.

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

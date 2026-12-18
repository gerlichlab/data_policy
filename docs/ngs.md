# NGS Data (incl. Nanopore)

Part of the lab [Data Management Policy](../README.md). This document covers all sequencing runs, including Nanopore data sequenced directly in-house.

## 1. Folder Structure

Every sequencing run has one `SequencingRuns` ID in FileMaker (FM17) and one folder per ID in three places:

* `ngs/<ID>/`: the Forskalle request files (`<ID>.csv`, `reqsheet_<request>.pdf`), the raw data until it is archived and then one link per raw data item into `archive/ngs/<ID>/`, and a short text note if the data is elsewhere. This folder is never archived or moved to cold storage.
* `archive/ngs/<ID>/`: the archived raw data (run folders, `tar`, `tar.gz`). Write-protected.
* `sequencing_data/<ID>/`: everything made in the lab: sample sheets, scripts, basecalling, processing and analysis.

All three are under `/groups/gerlich`. The top level of `ngs/` holds only ID folders (and `recovery/` for data restored from backup or cold storage). A combined folder named `<ID>_<ID>_.../` (e.g. `244_245_246/`) is allowed when the NGS facility split the samples of one request over several flowcells, so that the runs only make sense together.

### Notes in `ngs/<ID>/`

Notes explain where data is that is not linked:

* `cold_storage_batch<N>.txt`: in Azure cold storage, with the exact path.
* `seq_data_deleted.txt`: deliberately deleted (e.g. failed run, sequenced again under another ID).
* `same_as_ID<n>.txt`: same raw data as another ID.
* `seq_data_from_public_repo.txt`: downloaded from a public repository.

## 2. When New Data Arrives

1. Create the `SequencingRuns` entry first. Required: `Name` (file or run name), `FlowCellName` (all flowcells, comma-separated), `ExperimentID`, and in the `Description` the request (`R…`), multiplex (`M…`) and samples.
2. Download the data directly into `ngs/<ID>/`, promptly: VBCF may delete raw data after 4 weeks and demultiplexed data after 2 months, and keeps no long-term copy for us.
3. Save the Forskalle `samples.csv` as `<ID>.csv` and the request sheet in `ngs/<ID>/`. **Never open and re-save the CSV in Excel.**
4. Twice a year, together with the rolling archive of the experiment folders, the cold storage manager moves the raw data from `ngs/<ID>/` into `archive/ngs/<ID>/` and links it from `ngs/<ID>/`. Moves into the archive are done with the `gerlich_fileadmin` account (the only one that can write to `archive/`), preferably by drag and drop in Windows Explorer. A Linux `mv` keeps the write permission of the source, so after a Linux `mv` the permissions must be reset.

## 3. Cold Storage

The steps common to all data types (Storage Explorer, upload, checks, logs, restoring) are in [Cold Storage](cold_storage.md). Data is uploaded to `ngs/batch<N>/<ID>/` in container `gerlicharchive`.

1. When the raw data is no longer in active use, the user sets `ForColdstorage` in the `SequencingRuns` entry.
2. The cold storage manager adds `ColdstorageBatch` in FileMaker, then uploads the data from `archive/ngs/<ID>/` (or from `ngs/<ID>/` if it has not been archived yet) and checks the upload ([Cold Storage, Section 4](cold_storage.md#4-check-the-upload)). Upload the data itself, never links; AzCopy uploads a symlink as an empty file.
3. Only after that check is the local copy deleted.
4. The cold storage manager adds every item to the register `labinfo/Miscellaneous/archive_logs/ngs/ngs_cold_storage.csv` (batch, ID, file name) and keeps the logs in `labinfo/Miscellaneous/archive_logs/ngs/batch<N>/` ([Cold Storage, Section 5](cold_storage.md#5-keep-the-logs)). The register must agree with `ForColdstorage` and `ColdstorageBatch` in FileMaker.
5. The links in `ngs/<ID>/` are removed and replaced by a `cold_storage_batch<N>.txt` note. The folder and its Forskalle files stay.

   The register has the columns `batch,sequencing_run,file_name` (one row per file or run folder, e.g. `1,13,190925_A00700_0065_BHGJ5CDRXX`). Example note (`ngs/13/cold_storage_batch1.txt`):

   ```text
   The raw data of this sequencing run is in the group's Azure cold storage
   (gerlichvbc, container gerlicharchive), batch 1:
     ngs/batch1/13/190925_A00700_0065_BHGJ5CDRXX
   Listed in labinfo/Miscellaneous/archive_logs/ngs/ngs_cold_storage.csv. To get the data back, ask IT to
   restore it (takes up to 15 h; downloads are costly).
   ```

Raw data is deleted without cold storage only for failed runs that were repeated. In that case write a `seq_data_deleted.txt` note and add a line to the FileMaker entry.

## 4. Contacts

* Data curation: Dmitry Mylarshchikov
* Cold storage: Valerio Sorichetti (see [Roles and Responsibilities](../README.md#6-roles-and-responsibilities))

## 5. Folder README

The file `/groups/gerlich/ngs/README.txt` gives a short overview of the folder for anyone browsing it. Its text is reproduced below; when this document changes, update `README.txt` on the server to match.

```text
NGS RAW DATA  (/groups/gerlich/ngs)
====================================

This folder holds the raw sequencing data of the lab, one folder per
sequencing run. The full rules are in the lab data policy (data_policy
repo on the lab GitHub, docs/ngs.md).


WHAT IS IN THIS FOLDER
----------------------
<ID>/                One folder per SequencingRuns ID in FileMaker (FM17).
<ID>_<ID>_.../       Combined folder, only when the NGS facility split the
                     samples of one request over several flowcells
                     (e.g. 244_245_246/).
recovery/            Data restored from backup or cold storage.
README.txt           This file.

Nothing else belongs at this level: no scripts, analysis or loose files.


WHAT IS IN AN <ID> FOLDER
-------------------------
<ID>.csv                   Forskalle samples.csv, saved under the run ID.
                           Never open and re-save it in Excel.
reqsheet_<request>.pdf     Forskalle request sheet.
raw data or links          The raw data until it is archived, then one
                           link per item into archive/ngs/<ID>/.
a note (.txt)              If the raw data is not linked here, a note
                           says where it is:
  cold_storage_batch<N>.txt       in Azure cold storage (exact path inside)
  seq_data_deleted.txt            deliberately deleted (e.g. failed run,
                                  sequenced again under another ID)
  same_as_ID<n>.txt               same raw data as run <n>
  seq_data_from_public_repo.txt   downloaded from a public repository

These folders are never archived or moved to cold storage.


RELATED FOLDERS
---------------
/groups/gerlich/archive/ngs/<ID>/     Archived raw data (write-protected).
/groups/gerlich/sequencing_data/<ID>/ Everything made in the lab: sample
                                      sheets, scripts, basecalling,
                                      processing and analysis.


NEW RUN
-------
1. Create the SequencingRuns entry in FileMaker first (Name, FlowCellName,
   ExperimentID; request R..., multiplex M... and samples in Description).
2. Download the data promptly into ngs/<ID>/: VBCF may delete raw data
   after 4 weeks and demultiplexed data after 2 months.
3. Save samples.csv as <ID>.csv and the request sheet here.


CONTACTS
--------
NGS data curation: Dmitry Mylarshchikov
Cold storage:      Valerio Sorichetti
```

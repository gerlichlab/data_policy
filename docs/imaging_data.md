# Tracing Image Data

Part of the lab [Data Management Policy](../README.md). This document covers the image data of tracing runs in `/groups/gerlich/imaging_data`.

## 1. Folder Structure

Every tracing run has one Tracing Runs entry in FileMaker and one folder `imaging_data/<ID>/`, named with the Tracing Runs ID (not the Experiment ID). Inside it:

* `images_raw/`: the raw images.
* `cold_storage_batch<N>.txt`: once the raw data is in cold storage, a note giving its cold storage path (see Section 2, step 9).
* `images_raw_recovery/`: raw data restored from cold storage, only while it is needed (see [Cold Storage, Section 7](cold_storage.md#7-restoring-data)).
* `images_zarr3/`: the images converted to ZARR. *(Note: `images_zarr3` (Zarr 3 format) superseded `images_zarr` in November 2026, so some older folders may still contain `images_zarr` (Zarr 2 format).)*

The top level of `imaging_data/` also holds:

* `batch<N>/`: staging folders for cold storage batches, used only by the cold storage manager.
* `DATA_TEMPLATE/`: an empty folder template (`images_raw/nuc_images_raw/`, `images_raw/seq_images_raw/`) that pipeline users copy to set up a new run folder.

Test runs, test output, scripts and logs do not belong in `imaging_data/`.

## 2. Protocol

The steps common to all data types (Storage Explorer, upload, checks, logs, restoring) are in [Cold Storage](cold_storage.md).

1. The user creates the Tracing Runs entry in FileMaker and the corresponding folder `imaging_data/<ID>/` (e.g. by copying `DATA_TEMPLATE/`).
2. The user runs the experiment. The raw data is saved in `imaging_data/<ID>/images_raw`.
3. The user converts the raw data to ZARR (saved in `imaging_data/<ID>/images_zarr3`) and analyzes the experiment.
4. Once the raw data is converted to ZARR and the experiment is analyzed, the raw data is ready to be moved to cold storage. The user tags the Tracing Runs entry in FileMaker as `ForColdstorage`.
5. The cold storage manager adds the appropriate `ColdstorageBatch` number to all the FileMaker entries with raw data ready to move to cold storage.
6. The cold storage manager moves the raw data corresponding to the latest `ColdstorageBatch` number to the appropriate folder (e.g. `imaging_data/batch999/9999/images_raw`), uploads the data to cold storage and checks the upload ([Cold Storage, Section 4](cold_storage.md#4-check-the-upload)). Upload the data itself, never links; AzCopy uploads a symlink as an empty file.
7. Only after it has been verified that (a) the raw data was correctly converted to ZARR and (b) the upload passed the check above is the local `images_raw` deleted. For (a), the user's `ForColdstorage` tag (step 4) confirms that the conversion is correct; the cold storage manager checks that the run's ZARR folder (`images_zarr3/`, or `images_zarr/` in older runs) exists and is not empty.
8. The cold storage manager adds every uploaded run to the register in `labinfo/Miscellaneous/archive_logs/imaging_data/` (one row per Tracing Run: batch, ID, Experiment ID, run details and cold storage path): `tracing_runs_imaging_data_cold_storage.csv` for runs in `imaging_data/<ID>/`, and `tracing_runs_experiments_cold_storage.csv` for older runs whose data was in an experiment folder. It keeps the logs in `labinfo/Miscellaneous/archive_logs/imaging_data/batch<N>/` ([Cold Storage, Section 5](cold_storage.md#5-keep-the-logs)). The register must agree with `ForColdstorage` and `ColdstorageBatch` in FileMaker. The Experiment ID can hold two IDs written together (e.g. `65686701`): the original experiment (`6568`) and the sample preparation (`6701`), since cells prepared once can be used for several experiments.
9. The cold storage manager writes a note `cold_storage_batch<N>.txt` in `imaging_data/<ID>/`, giving the cold storage path (`imaging_data/batch<N>/<ID>/` in container `gerlicharchive`) and the register. For older runs whose raw data was in an experiment folder, the note is named `cold_storage_batch<N>_run<ID>.txt` and goes in the folder that held the raw data, next to any link to it.

   Example note (`imaging_data/86/cold_storage_batch7.txt`):

   ```text
   The raw images of tracing run 86 are in the group's Azure cold storage
   (gerlichvbc, container gerlicharchive), batch 7:
     imaging_data/batch7/86/
   Listed in labinfo/Miscellaneous/archive_logs/imaging_data/tracing_runs_imaging_data_cold_storage.csv. To get the data back, ask IT to
   restore it (downloads are costly).
   ```

   For older runs, the note adds a line `Originally in <folder that held the raw data>` after the cold storage path, and names the register `tracing_runs_experiments_cold_storage.csv`.

   Both registers have the same columns:

   ```text
   coldstorage_batch,tracing_run_id,experiment_id,date_of_acquisition,repeat,who,modality,cell_line_clone_id,cell_line_name,sample_condition,synchronization,oligopool_set,amplification_primer_pair,bead_used,location,coldstorage_path,upload_logs
   ```

   `location` is the folder that held the raw data (filled for older runs only), `coldstorage_path` is e.g. `gerlicharchive/imaging_data/batch7/86/`, and `upload_logs` is the log folder, e.g. `labinfo/Miscellaneous/archive_logs/imaging_data/batch7/`.

## 3. ZARR Data

1. Eventual deletion of the ZARR data (saved in `imaging_data/<ID>/images_zarr3`) is the responsibility of the user.
2. If needed, the ZARR files can be regenerated from the raw data on cold storage, after recovery of the latter.
3. ZARR deletion is much faster if done directly on the cluster. To do so:
   * Connect to the cluster: `ssh [YOUR_USERNAME]@atlas.cbenext.vbc.ac.at`
   * Move to the directory where the `images_zarr3` to be deleted is located: `cd /groups/gerlich/imaging_data/<ID>`
   * Make sure that you are in the correct location by running `pwd` (present working directory): it should show `/groups/gerlich/imaging_data/<ID>`
   * Run command to delete the zarr folder: `rm -rf images_zarr3` (NB: This is a **forced and recursive delete operation** which will delete the whole `images_zarr3` folder without asking for confirmation!).

## 4. Contacts

* Data curation: Thomas Steinacker
* Cold storage: Valerio Sorichetti (see [Roles and Responsibilities](../README.md#6-roles-and-responsibilities))

## 5. Folder README

The file `/groups/gerlich/imaging_data/README.txt` gives a short overview of the folder for anyone browsing it. Its text is reproduced below; when this document changes, update `README.txt` on the server to match.

```text
TRACING IMAGE DATA  (/groups/gerlich/imaging_data)
===================================================

This folder holds the image data of the tracing runs, one folder per
run. The full rules are in the lab data policy (data_policy repo on the
lab GitHub, docs/imaging_data.md).


WHAT IS IN THIS FOLDER
----------------------
<ID>/            One folder per Tracing Runs ID in FileMaker
                 (the Tracing Runs ID, not the Experiment ID).
batch<N>/        Staging folder for cold storage batch <N>, used only by
                 the cold storage manager. Emptied after the upload.
DATA_TEMPLATE/   Empty folder template for a new run (see below).
README.txt       This file.

Nothing else belongs at this level: no test runs, test output, scripts
or logs.


WHAT IS IN AN <ID> FOLDER
-------------------------
images_raw/        Raw images (nuc_images_raw/, seq_images_raw/).
images_zarr3/      Images converted to ZARR (Zarr 3 format).
                   images_zarr3 superseded images_zarr in November 2026,
                   so older runs may have images_zarr/ (Zarr 2) instead.
config.yaml, rounds.json, signal.json
                   looptrace configuration for the run.
Analysis_*/        looptrace analysis runs.
cold_storage_batch<N>.txt
                   Once images_raw/ is in cold storage: where it is
                   and how to get it back.
images_raw_recovery/
                   Raw data restored from cold storage (by IT), only
                   while it is needed.


NEW RUN
-------
1. Create the Tracing Runs entry in FileMaker.
2. Copy DATA_TEMPLATE/ to imaging_data/<ID>/ (with <ID> the Tracing Runs
   ID). This gives you the empty images_raw/nuc_images_raw/ and
   images_raw/seq_images_raw/ folders.
3. Save the raw images there, convert them to ZARR and analyze.


COLD STORAGE
------------
When the raw data is converted and the run is analyzed, tag the Tracing
Runs entry as ForColdstorage. The cold storage manager uploads
images_raw/ to cold storage and deletes the local copy only after the
upload has been checked. The ZARR data stays here; deleting it later is
the responsibility of the user (fastest on the cluster, see the policy).

Registers of uploaded runs:
  /groups/gerlich/labinfo/Miscellaneous/archive_logs/imaging_data/
    tracing_runs_imaging_data_cold_storage.csv   (runs in imaging_data/)
    tracing_runs_experiments_cold_storage.csv    (older runs in experiments/)
Upload logs:
  /groups/gerlich/labinfo/Miscellaneous/archive_logs/imaging_data/batch<N>/


CONTACTS
--------
Tracing data curation: Thomas Steinacker
Cold storage:          Valerio Sorichetti
```

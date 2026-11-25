# Data Management Policy

**Date:** November 2026

## 1. General Data Documentation
Proper documentation and storage are mandatory for every experiment performed and piece of data produced. All records are owned and archived by the institute. 

* **No Local Storage:** All data related to an experiment must be strictly stored on the institute’s server.
* **Database Entries (FileMaker):** All experimental work must be documented in detail in our FileMaker Database. A new experiment ID must be created for each experiment. FileMaker entries must contain the aim, a brief description, and the results.
  * **Data Retention Policy Note:** Within the summary field, a brief description must be written under the heading "Data retention policy" explaining why the data is needed or why it has been reduced.
* **Electronic Lab Notebook (ELabJournal):** All experimental details must be documented on a daily basis in ELabJournal. Entries must reference the FileMaker entry by using the same ID and experiment title. Required fields include:
  * Title / Project – Task
  * Brief description / Scheme / Aims
  * Materials
  * Methods (Experimental procedure)
  * Results
  * Summary of conclusions (hypotheses and troubleshooting) — *Do not skip this step.*
  * Daily entries should also reflect planning, reflection, and troubleshooting notes.
* **Member Folders:** Presentations, talks, grant applications, and posters should be stored within your individual member folder.

## 2. Server Folder Structure 
Folder structures for raw data and materials are strictly standardized based on the FileMaker Experiment ID. 

* Folders are grouped into parent folders by hundreds (e.g., the folder `Experiments_004100` contains experiments 4100 to 4199).
* Create an experiment folder for your data, named with your six-digit, zero-padded Experiment ID (e.g. `006400`), within the corresponding parent folder (`Experiments_006400`).
* **NGS and Tracing Data:** Data for Sequencing and Tracing are detached from standard experiments. NGS data reside in `/groups/gerlich/ngs`, in numbered folders corresponding to the sequencing runs. Tracing data reside in `/groups/gerlich/imaging_data`, handled similarly through a separate table ("Tracing Runs").
  * **NGS Documentation (incl. Nanopore):** Every sequencing run has one `SequencingRuns` ID in FileMaker (FM17) and one folder per ID in three places:
    * `ngs/<ID>/`: the Forskalle request files (`<ID>.csv`, `reqsheet_<request>.pdf`), the raw data until it is archived and then one link per raw data item into `archive/ngs/<ID>/`, and a short text note if the data is elsewhere. This folder is never archived or moved to cold storage.
    * `archive/ngs/<ID>/`: the archived raw data (run folders, `tar`, `tar.gz`). Write-protected.
    * `sequencing_data/<ID>/`: everything made in the lab: sample sheets, scripts, basecalling, processing and analysis.

    The top level of `ngs/` holds only ID folders (and `recovery/` for data restored from backup or cold storage).

    **When new data arrives:**
    1. Create the `SequencingRuns` entry first. Required: `Name` (file or run name), `FlowCellName` (all flowcells, comma-separated), `ExperimentID`, and in the `Description` the request (`R…`), multiplex (`M…`) and samples.
    2. Download the data directly into `ngs/<ID>/`, promptly: VBCF may delete raw data after 4 weeks and demultiplexed data after 2 months, and keeps no long-term copy for us.
    3. Save the Forskalle `samples.csv` as `<ID>.csv` and the request sheet in `ngs/<ID>/`. **Never open and re-save the CSV in Excel.**
    4. Twice a year, together with the rolling archive of the experiment folders, the cold storage manager moves the raw data from `ngs/<ID>/` into `archive/ngs/<ID>/` and links it from `ngs/<ID>/`. Moves into the archive are done by drag and drop in Windows Explorer. A Linux `mv` keeps the write permission of the source, so it needs a permission reset afterwards.

    **Notes in `ngs/<ID>/`** explain where data is that is not linked:
    * `cold_storage_batch<N>.txt`: in Azure cold storage, with the exact path.
    * `seq_data_deleted.txt`: deliberately deleted (e.g. failed run, sequenced again under another ID).
    * `same_as_ID<n>.txt`: same raw data as another ID.
    * `seq_data_from_public_repo.txt`: downloaded from a public repository.

## 3. What Data to Keep
When recording or analyzing data, continuously evaluate what needs to be retained to prevent storage overflow. 

* **"Published data" and Publishable Data:** When retaining data, note that selecting the "published data" field also applies to "publishable data" (data with potential for future publications). **This also includes data that is only used in your thesis.** This data should be retained safely. 
* **Long-Term Reference Data:** Full details and core data concerning the creation of new cell lines, plasmids, or similar fundamental resources should be kept in full. **This type of data must always be marked as "published data".**
* **Data Reduction for Tests/Pilots:** For optimization, test, or failed pilot experiments, do not keep the full dataset. Keeping one representative example image or outcome is sufficient. When doing this, you must explicitly state this in your FileMaker entry *(e.g., noting that only representative raw data was kept, and that while analysis data remains, the overall size has been massively reduced)*.

**General Data Reduction Rules:**
* **Reproducible Data:** All data that can be easily reproduced via computational pipelines or scripts should be removed if it is not needed in the foreseeable future.
* **Intermediate Pipeline Processing Data:** Document exactly how your analysis was performed, but do not save the output of every intermediate step. Intermediate data generated in computational pipelines or manual, pipeline-like processes (including, but not limited to, image analysis) that can be easily regenerated should be removed if no immediate future use is foreseen, as keeping it multiplies required storage unnecessarily.

## 4. Archiving and Cold Storage Rules
We utilize two distinct cold archiving systems: a **sequential rolling archive** for general experiments based on ID cutoffs, and a **non-sequential batch system** for removing large raw datasets no longer in active use.

### A. Sequential Rolling Archive (General Experiments)
General experiment archiving occurs automatically in sequential order based on experiment ID cutoffs and elapsed time. 
* **Read-Only Archive Cutoff:** Currently, experiments with an ID **< 6500** will become strictly **read-only**. This is the current cutoff and usually corresponds to experiments that are **older than 6 months**. *(To check: confirm this cutoff is still current.)*
* **Cold Storage Cutoff:** Currently, experiments with an ID **< 4800** will be entirely moved to **cold storage**. This is the current cutoff and usually corresponds to experiments that are **older than 6 years**. *(To check: confirm this cutoff is still current.)*
* **Standard Rolling Archive:** Twice a year, active experiment folders older than 6 months will also be moved to a read-only archive folder. A shortcut link will be created in the original location for access. **This process is done to protect your data from accidental deletion or modification. We only maintain backup snapshots for 6 months; therefore, if data is accidentally lost or altered and goes unnoticed within that 6-month timeframe, we will not have a backup snapshot to recover it from. Making older data read-only prevents this loss.** 
  * If this older data requires future re-analysis, do not edit the archive; instead, create a new experiment ID and folder. Please do not copy raw data into this folder from the archived experiment. Make your analysis point to the old experiment or symlink raw data into this new experiment.

### B. Non-Sequential Batch Archiving (Large Raw Data)
Large raw data forms a separate volume pipeline and is explicitly tagged and archived in distinct batches.
* **Cold Storage Assignment:** Two FileMaker fields manage these workflows (`ForColdstorage` and `ColdstorageBatch`). **Please note that this specific storage assignment workflow is only applicable for NGS data and Tracing image data.** Data marked for cold storage will be transferred into cold storage during the next available batch assignment when it is no longer deemed needed on active storage.

### Protocol for tracing image data:

1. The user creates the Tracing Runs entry in FileMaker and the corresponding folder `imaging_data/<ID>/`, named with the Tracing Runs ID (not the Experiment ID).
2. The user runs the experiment. The raw data is saved in `imaging_data/<ID>/images_raw`.
3. The user converts the raw data to ZARR (saved in `imaging_data/<ID>/images_zarr3`) and analyzes the experiment. *(Note: `images_zarr3` (Zarr 3 format) superseded `images_zarr` in November 2026, so some older folders may still contain `images_zarr` (Zarr 2 format).)*
4. Once the raw data is converted to ZARR and the experiment is analyzed, the raw data is ready to be moved to cold storage. The user tags the Tracing Runs entry in FileMaker as `ForColdstorage`.
5. The cold storage manager adds the appropriate `ColdstorageBatch` number to all the FileMaker entries with raw data ready to move to cold storage.
6. The cold storage manager moves the raw data corresponding to the latest `ColdstorageBatch` number to the appropriate folder (e.g. `imaging_data/batch999/9999/images_raw`), uploads the data to cold storage and checks the upload in the AzCopy log: large files must have gone up in blocks, and the byte total must match the data. Upload the data itself, never links; AzCopy uploads a symlink as an empty file.
7. Only after it has been verified that (a) the raw data was correctly converted to ZARR and (b) the upload passed the check above is the local `images_raw` deleted.
8. The cold storage manager keeps the AzCopy logs in `labinfo/Miscellaneous/archive_logs/imaging_data/batch<N>/`.

**Important**: 

1. Eventual deletion of the ZARR data (saved in `imaging_data/<ID>/images_zarr3`) is the responsibility of the user.
2. If needed, the ZARR files can be regenerated from the raw data on cold storage, after recovery of the latter.
3. ZARR deletion is much faster if done directly on the cluster. To do so:
   * Connect to the cluster: `ssh [YOUR_USERNAME]@atlas.cbenext.vbc.ac.at`
   * Move to the directory where the `images_zarr3` to be deleted is located: `cd /groups/gerlich/imaging_data/<ID>`
   * Make sure that you are in the correct location by running `pwd` (present working directory): it should show `/groups/gerlich/imaging_data/<ID>`
   * Run command to delete the zarr folder: `rm -rf images_zarr3` (NB: This is a **forced and recursive delete operation** which will delete the whole `images_zarr3` folder without asking for confirmation!).

### Protocol for NGS data:

1. When the raw data is no longer in active use, the user sets `ForColdstorage` in the `SequencingRuns` entry.
2. The cold storage manager adds `ColdstorageBatch` in FileMaker, then uploads the data from `archive/ngs/<ID>/` (or from `ngs/<ID>/` if it has not been archived yet) and checks the upload in the AzCopy log: large files must have gone up in blocks, and the byte total must match the data. Upload the data itself, never links; AzCopy uploads a symlink as an empty file.
3. Only after that check is the local copy deleted.
4. The cold storage manager adds every item to the register `labinfo/Miscellaneous/archive_logs/ngs_cold_storage.csv` (batch, ID, file name) and keeps the AzCopy logs in `labinfo/Miscellaneous/archive_logs/ngs/`. The register must agree with `ForColdstorage` and `ColdstorageBatch` in FileMaker.
5. The links in `ngs/<ID>/` are removed and replaced by a `cold_storage_batch<N>.txt` note. The folder and its Forskalle files stay.

Raw data is deleted without cold storage only for failed runs that were repeated. In that case write a `seq_data_deleted.txt` note and add a line to the FileMaker entry.

## 5. Reporting and Compliance Review
Compliance with the data policy is continuously monitored to preserve the structural integrity of the institute's work.

* **Twice-Yearly Storage Discussion:** We will hold a twice-yearly lab-wide discussion about data storage practices, optimization, and overall compliance.
* **Bi-Monthly Automated Reports:** Automated PDF reports will be sent out every two months detailing your data development and highlighting overly large experiment footprints. It will flag experiments missing text in the summary field (which must include the aim, a brief description, and the results). Furthermore, it will flag experiments where neither of the two category options—the "published data" field or the "Optimization/Test" field—have been selected.
* **Offboarding:** A finalized overall data report will be generated and reviewed when signing out and leaving the lab.

## 6. Roles and Responsibilities
* **Data Stewards & Entry:** **YOU** (The data producer and owner of the experiment are directly responsible for ensuring proper data entry).
* **Supervision:** It is the responsibility of your supervisor to assure that your records are kept thoroughly.
* **Data Curation Enforcers:** 
  * NGS: Dmitry Mylarshchikov
  * Tracing: Thomas Steinacker
  * General: Claudia Blaukopf
* **Cold Storage Management:** Valerio Sorichetti (the cold storage manager) is responsible for managing and executing transfers to cold storage of NGS and Tracing data. If he is unavailable, another bioinformatician takes over.
* **Rule Updates:** Any subsequent changes or updates to this policy are determined by lab consensus. The latest operational data policies are maintained on the lab GitHub (`data_policy` repo).

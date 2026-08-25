# Data Management Policy

**Date:** July 2026

## 1. General Data Documentation
Proper documentation and storage are mandatory for every experiment performed and piece of data produced. All records are owned and archived by the institute. 

* **No Local Storage:** All data related to an experiment must be strictly stored on the institute’s server.
* **Database Entries (Filemaker):** All experimental work must be documented in detail in our Filemaker Database. A new experiment ID must be created for each experiment. Filemaker entries must contain the aim, a brief description, and the results.
  * **Data Retention Policy Note:** Within the summary field, a brief description must be written under the heading "Data retention policy" explaining why the data is needed or why it has been reduced.
* **Electronic Lab Notebook (ELabJournal):** All experimental details must be documented on a daily basis in ELabJournal. Entries must reference the Filemaker entry by using the same ID and experiment title. Required fields include:
  * Title / Project – Task
  * Brief description / Scheme / Aims
  * Materials
  * Methods (Experimental procedure)
  * Results
  * Summary of conclusions (hypotheses and troubleshooting) — *Do not skip this step.*
  * Daily entries should also reflect planning, reflection, and troubleshooting notes.
* **Member Folders:** Presentations, talks, grant applications, and posters should be stored within your individual member folder.

## 2. Server Folder Structure 
Folder structures for raw data and materials are strictly standardized based on the Filemaker Experiment ID. 

* Folders are grouped into parent folders by hundreds (e.g., the folder `Experiments_004100` contains experiments 4100 to 4199).
* Create an experiment folder for your data with your unique Experiment ID within the corresponding parent folder.
* **NGS and Tracing Data:** Data for Sequencing and Tracing are detached from standard experiments. All data within the NGS folder will reside in a numbered folder (corresponding to the sequencing runs). A separate table ("Tracing Runs") handles Tracing data similarly. 
  * **NGS Documentation (incl. Nanopore):** For all sequencing runs, including Nanopore data sequenced directly in-house, the data must reside in the `ngs` folder. Sample requests downloaded from Forskalle as `.csv` files must be placed directly into the corresponding numbered run folder. It must be absolutely clear what each lane or barcode corresponds to—either directly within the FM17 entry or within the provided sample sheet.

## 3. What Data to Keep
When recording or analyzing data, continuously evaluate what needs to be retained to prevent storage overflow. 

* **"Published data" and Publishable Data:** When retaining data, note that selecting the "published data" field also applies to "publishable data" (data with potential for future publications). **This also includes data that is only used in your thesis.** This data should be retained safely. 
* **Long-Term Reference Data:** Full details and core data concerning the creation of new cell lines, plasmids, or similar fundamental resources should be kept in full. **This type of data must always be marked as "published data".**
* **Data Reduction for Tests/Pilots:** For optimization, test, or failed pilot experiments, do not keep the full dataset. Keeping one representative example image or outcome is sufficient. When doing this, you must explicitly state this in your Filemaker entry *(e.g., noting that only representative raw data was kept, and that while analysis data remains, the overall size has been massively reduced)*.

**General Data Reduction Rules:**
* **Reproducible Data:** All data that can be easily reproduced via computational pipelines or scripts should be removed if it is not needed in the foreseeable future.
* **Intermediate Pipeline Processing Data:** Document exactly how your analysis was performed, but do not save the output of every intermediate step. Intermediate data generated in computational pipelines or manual, pipeline-like processes (including, but not limited to, image analysis) that can be easily regenerated should be removed if no immediate future use is foreseen, as keeping it multiplies required storage unnecessarily.

## 4. Archiving and Cold Storage Rules
We utilize two distinct cold archiving systems: a **sequential rolling archive** for general experiments based on ID cutoffs, and a **non-sequential batch system** for removing large raw datasets no longer in active use.

### A. Sequential Rolling Archive (General Experiments)
General experiment archiving occurs automatically in sequential order based on experiment ID cutoffs and elapsed time. 
* **Read-Only Archive Cutoff:** Currently, experiments with an ID **< 6500** will become strictly **read-only**. This is the current cutoff and usually corresponds to experiments that are **older than 6 months**. 
* **Cold Storage Cutoff:** Currently, experiments with an ID **< 4800** will be entirely moved to **cold storage**. This is the current cutoff and usually corresponds to experiments that are **older than 6 years**.
* **Standard Rolling Archive:** Twice a year, active experiment folders older than 6 months will also be moved to a read-only archive folder. A shortcut link will be created in the original location for access. **This process is done to protect your data from accidental deletion or modification. We only maintain backup snapshots for 6 months; therefore, if data is accidentally lost or altered and goes unnoticed within that 6-month timeframe, we will not have a backup snapshot to recover it from. Making older data read-only prevents this loss.** 
  * If this older data requires future re-analysis, do not edit the archive; instead, create a new experiment ID and folder. Please do not copy raw data into this folder from the archived experiment. Make your analysis point to the old experiment or symlink raw data into this new experiment.

### B. Non-Sequential Batch Archiving (Large Raw Data)
Large raw data forms a separate volume pipeline and is explicitly tagged and archived in distinct batches.
* **Cold Storage Assignment:** New Filemaker fields have been implemented to manage these workflows (`ForColdstorage` and `ColdstorageBatch`). **Please note that this specific storage assignment workflow is only applicable for NGS data and Tracing image data.** Data marked for cold storage will be transferred into cold storage during the next available batch assignment when it is no longer deemed needed on active storage.

### Protocol for tracing image data:

1. The user creates the Filemaker entry for the experiment and the appropriate `imaging_data` subfolder, `imaging_data/[PATH_TO_EXPERIMENT_FOLDER]`.
2. The user runs the experiment. The raw data is saved in `imaging_data/[PATH_TO_EXPERIMENT_FOLDER]/images_raw`.
3. The user converts the raw data to ZARR (saved in `imaging_data/[PATH_TO_EXPERIMENT_FOLDER]/images_zarr`) and analyzes the experiment.
4. Once the raw data is converted to ZARR and the experiment is analyzed, the raw data is ready to be moved to cold storage. The user tags the experiment's Filemaker entry as `ForColdstorage`.
5. The user (or the bioinformatician) adds the appropriate `ColdstorageBatch` number to all the Filemaker entries with raw data ready to move to cold storage.
6. The user (or the bioinformatician) moves the raw data corresponding to the latest `ColdstorageBatch` number to the appropriate folder (e.g. `imaging_data/batch999/9999/images_raw`) and uploads the data to cold storage.

**Important**: 

1. Eventual deletion of the ZARR data (saved in `imaging_data/[PATH_TO_EXPERIMENT_FOLDER]/images_zarr`) is the responsibility of the user.
2. If needed, the ZARR files can be regenerated from the raw data on cold storage, after recovery of the latter.
3. ZARR deletion is much faster if done directly on the cluster. To do so:
   * Connect to the cluster: `ssh [YOUR_USERNAME]@cbe.vbc.ac.at`
   * Move to the directory where the `images_zarr` to be delete is located: `cd /groups/gerlich/imaging_data/[PATH_TO_EXPERIMENT_FOLDER]`
   * Make sure that you are in the correct location by running `pwd` (present working directory): it should show `/groups/gerlich/imaging_data/[PATH_TO_EXPERIMENT_FOLDER]`
   * Run command to delete the zarr folder: `rm -rf images_zarr` (NB: This is a **forced and recursive delete operation** which will delete the whole images_zarr folder without asking for confirmation!).


## 5. Reporting and Compliance Review
Compliance with the data policy is continuously monitored to preserve the structural integrity of the institute's work.

* **Bi-Annual Storage Discussion:** We will hold a bi-annual lab-wide discussion about data storage practices, optimization, and overall compliance.
* **Bi-Monthly Automated Reports:** Automated PDF reports will be sent out every two months detailing your data development and highlighting overly large experiment footprints. It will flag experiments missing text in the summary field (which must include the aim, a brief description, and the results). Furthermore, it will flag experiments where neither of the two category options—the "published data" field or the "Optimization/Test" field—have been selected.
* **Offboarding:** A finalized overall data report will be generated and reviewed when signing out and leaving the lab.

## 6. Roles and Responsibilities
* **Data Stewards & Entry:** **YOU** (The data producer and owner of the experiment are directly responsible for ensuring proper data entry).
* **Supervision:** It is the responsibility of your supervisor to assure that your records are kept thoroughly.
* **Data Curation Enforcers:** 
  * NGS: Dmitry Mylarshchikov
  * Tracing: Thomas Steinacker
  * General: Claudia Blaukopf
* **Cold Storage Management:** Valerio Sorichetti is responsible for managing and executing active transfers to Cold Storage.
* **Rule Updates:** Any subsequent changes or updates to this policy are determined by lab consensus. The latest operational data policies are maintained on the lab GitHub (`data_policy` repo).

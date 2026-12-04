# Data Management Policy

**Date:** November 2026

**Documents:** this policy is complemented by:

* [Experiment Folders](docs/experiments.md): moving experiment folders into the read-only archive and to cold storage.
* [NGS Data](docs/ngs.md): sequencing runs (incl. Nanopore): folders, archiving and cold storage.
* [Tracing Image Data](docs/imaging_data.md): tracing runs: folders, cold storage and ZARR data.
* [Cold Storage](docs/cold_storage.md): the cold storage procedure common to all data types.
* [Archive Timeline](docs/archive_timeline.md): current archive and cold storage cutoffs, and planned steps.

**Background:** the slides [Good Enough Research Data Management](docs/good_enough_research_data_management.pdf) (December 2026) explain the principles behind this policy: why data loses its value over time, the storage situation, one ID per experiment, the folder structure and the archive.

## 1. General Data Documentation
Proper documentation and storage are mandatory for every experiment performed and piece of data produced. All records are owned and archived by the institute. 

* **No Local Storage:** All data related to an experiment must be strictly stored on the institute’s server.
* **Database Entries (FileMaker):** All experimental work must be documented in detail in our FileMaker Database. A new experiment ID must be created for each experiment. FileMaker entries must contain the aim, a brief description, and the results.
  * **Data Retention Policy Note:** Within the summary field, a brief description must be written under the heading "Data retention policy" explaining why the data is needed or why it has been reduced.
* **Electronic Lab Notebook (ELabJournal):** All experimental details must be documented on a daily basis in [ELabJournal](https://vbc.elabjournal.com). Entries must reference the FileMaker entry by using the same ID and experiment title. Required fields include:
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
* **NGS and Tracing Data:** Data for Sequencing and Tracing are detached from standard experiments and follow their own documents:
  * **NGS data (incl. Nanopore)** reside in `/groups/gerlich/ngs`, one folder per `SequencingRuns` ID. See [NGS Data](docs/ngs.md).
  * **Tracing data** reside in `/groups/gerlich/imaging_data`, one folder per Tracing Runs ID. See [Tracing Image Data](docs/imaging_data.md).

## 3. What Data to Keep
When recording or analyzing data, continuously evaluate what needs to be retained to prevent storage overflow. 

* **"Published data" and Publishable Data:** When retaining data, note that selecting the "published data" field also applies to "publishable data" (data with potential for future publications). **This also includes data that is only used in your thesis.** This data should be retained safely. 
* **Long-Term Reference Data:** Full details and core data concerning the creation of new cell lines, plasmids, or similar fundamental resources should be kept in full. **This type of data must always be marked as "published data".**
* **Data Reduction for Tests/Pilots:** For optimization, test, or failed pilot experiments, do not keep the full dataset. Keeping one representative example image or outcome is sufficient. When doing this, you must explicitly state this in your FileMaker entry *(e.g., noting that only representative raw data was kept, and that while analysis data remains, the overall size has been massively reduced)*.
* **"Optimization/Test" Field:** Tick the "Optimization/Test" field in FileMaker for every test, pilot or optimization experiment. Every experiment must have either "published data" or "Optimization/Test" ticked; experiments with neither, including older ones, are flagged in the automated reports (see Section 5).

**General Data Reduction Rules:**
* **Reproducible Data:** All data that can be easily reproduced via computational pipelines or scripts should be removed if it is not needed in the foreseeable future.
* **Intermediate Pipeline Processing Data:** Document exactly how your analysis was performed, but do not save the output of every intermediate step. Intermediate data generated in computational pipelines or manual, pipeline-like processes (including, but not limited to, image analysis) that can be easily regenerated should be removed if no immediate future use is foreseen, as keeping it multiplies required storage unnecessarily.

## 4. Archiving and Cold Storage Rules
We utilize two distinct cold archiving systems: a **sequential rolling archive** for general experiments based on ID cutoffs, and a **non-sequential batch system** for removing large raw datasets no longer in active use.

Both use the same cold storage procedure (upload, checks, logs and restoring), described in [Cold Storage](docs/cold_storage.md). What is specific to each data type is in its own document: [Experiment Folders](docs/experiments.md), [NGS Data](docs/ngs.md) and [Tracing Image Data](docs/imaging_data.md).

### A. Sequential Rolling Archive (General Experiments)
General experiment archiving is done by hand, in sequential order, based on experiment ID cutoffs and elapsed time.
* **Read-Only Archive Cutoff:** Currently, experiments with an ID **< 6500** will become strictly **read-only**. This is the current cutoff and usually corresponds to experiments that are **older than 6 months**.
* **Cold Storage Cutoff:** Currently, experiments with an ID **< 4800** will be entirely moved to **cold storage**. This is the current cutoff and usually corresponds to experiments that are **older than 6 years**.
* **Status and Planned Steps:** Where these moves stand and the next planned cutoffs are in the [Archive Timeline](docs/archive_timeline.md).
* **Protocol:** How experiment folders are moved into the read-only archive and from there to cold storage is in [Experiment Folders](docs/experiments.md).
* **Standard Rolling Archive:** Twice a year, active experiment folders older than 6 months will also be moved to a read-only archive folder. A shortcut link will be created in the original location for access (see [Experiment Folders](docs/experiments.md#2-read-only-archive)). **This process is done to protect your data from accidental deletion or modification. We only maintain backup snapshots for 6 months; therefore, if data is accidentally lost or altered and goes unnoticed within that 6-month timeframe, we will not have a backup snapshot to recover it from. Making older data read-only prevents this loss.** 
  * If this older data requires future re-analysis, do not edit the archive; instead, create a new experiment ID and folder. Please do not copy raw data into this folder from the archived experiment. Make your analysis point to the old experiment or symlink raw data into this new experiment.

### B. Non-Sequential Batch Archiving (Large Raw Data)
Large raw data forms a separate volume pipeline and is explicitly tagged and archived in distinct batches.
* **Cold Storage Assignment:** Two FileMaker fields manage these workflows (`ForColdstorage` and `ColdstorageBatch`). **Please note that this specific storage assignment workflow is only applicable for NGS data and Tracing image data.** Data marked for cold storage will be transferred into cold storage during the next available batch assignment when it is no longer deemed needed on active storage. The protocols are in [NGS Data, Section 3](docs/ngs.md#3-cold-storage) and [Tracing Image Data, Section 2](docs/imaging_data.md#2-protocol).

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
  * General: Claudia Blaukopf, Christoph Langer, Valerio Sorichetti
* **Cold Storage Management:** Valerio Sorichetti (the cold storage manager) is responsible for managing and executing transfers to cold storage of experiment folders, NGS data and Tracing data. If he is unavailable, another bioinformatician takes over.
* **Rule Updates:** Any subsequent changes or updates to this policy are determined by lab consensus. The latest operational data policies are maintained on the lab GitHub (`data_policy` repo).

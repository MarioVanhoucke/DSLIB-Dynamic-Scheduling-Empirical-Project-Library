# PSLIB – Empirical Project Database for Dynamic Scheduling

PSLIB is an empirical project database for **baseline scheduling, risk analysis, and project control** within the Dynamic Scheduling (DS) framework.

**Last update:** December 2026 (v4.0)

---

## Citation

This dataset was originally presented in the following paper, which should be cited whenever the dataset or any part of its data is used:

- Batselier, J. & Vanhoucke, M. (2015). Construction and evaluation framework for a real-life project database. International Journal of Project Management, 33(3), 697–710.  
- https://doi.org/10.1016/j.ijproman.2014.09.004

At the time of publication (2015), the database contained **52 projects**. Since then, the dataset has been substantially expanded.

The updated version (December 2024) contains **203 projects**, while the current release contains **231 projects**.

A detailed description and analysis of the expanded dataset can be found in the following books:

- Vanhoucke, M. (2023). *The illusion of control: Project data, computer algorithms and human intuition for project management and control.* Springer.  
- Vanhoucke, M. (2024). *A quest for projects with scarce resources: Seeking schedule intelligence through project data discovery.* Springer.

Users are strongly encouraged to also reference these books when the extended dataset is used in full or when analyses rely on the enriched and expanded project collection. However, the 2015 journal paper remains the primary reference for the dataset.

---

## Problem Overview

PSLIB is an abbreviation for **“Dynamic Scheduling Library” (DSLIB)**.

The **Dynamic Scheduling (DS) framework** integrates:

- Baseline scheduling  
- Schedule risk analysis  
- Project control  

Each project file in the dataset may contain data for these three dimensions (though not always fully complete).

More information on the DS framework can be found in the following books:

- Vanhoucke, M. (2014). *Integrated project management and control: First comes the theory, then the practice (1st ed.).* Springer.  
- Vanhoucke, M. (2013). *Project management with dynamic scheduling: Baseline scheduling, risk analysis and project control (2nd ed.).* Springer.  
- Vanhoucke, M. (2016). *Integrated project management sourcebook: A technical guide to project scheduling, risk and control (1st ed.).* Springer.  
- Vanhoucke, M. (2018). *The data-driven project manager: A statistical battle against project obstacles (1st ed.).* Springer.
- Vanhoucke, M. (2023). *The illusion of control: Project data, computer algorithms and human intuition for project management and control.* Springer.  
- Vanhoucke, M. (2024). *A quest for projects with scarce resources: Seeking schedule intelligence through project data discovery.* Springer.
- Vanhoucke, M. (2026). *Data-driven project management with Python :Optimizing schedules, simulating risk and analyzing project performance through 10 example experiments (1st ed.).* Springer.  

---

## Download the Repository

The DSLIB repository contains the following materials:

- **Analysis sheet (Excel):** Overview of all projects in a structured MS Excel format. The *Updates* sheet lists all changes made to each project.  
- **Folder: ProTrack** – Contains each project in the ProTrack 4.0 format (.p4x)  
- **Folder: Excel** – Contains an Excel file for each project (exported from ProTrack 4.0)  
- **Folder: Project Card** – Contains a summary card for each project, following the guidelines in Batselier & Vanhoucke (2015)

**ProTrack 4.0** is the web-based version of ProTrack: open it in your browser at https://mariovanhoucke.github.io/protrack (no installation needed). It opens the .p4x files as well as the older .p2x files, and its *Open DSLIB online* button loads the complete library at once for project data analysis (database overview, calibration of risk profiles and reference class forecasting).

**ProTrack 3** (the older Windows program) cannot open .p4x files. Users of ProTrack 3 can use the previous release DSLIB v3.4 (.p2x files, without the 4.0 corrections): https://github.com/MarioVanhoucke/DSLIB-Dynamic-Scheduling-Empirical-Project-Library/releases/tag/DSLIB_v3.4

---
## Versioning Scheme

Versions follow the format **vX.Y**:

- **X** = major update when new projects are added or the library is restructured
- **Y** = minor update when only the MS Excel file is updated or an existing project is corrected
(reset to 0 when X increases)

**Note:** When a new release is published, the previous release is removed, except DSLIB v3.4, which is kept for users of ProTrack 3. Please always use the latest version.

**Last update:** v4.0 (December 2026): all project files have been checked and corrected with ProTrack 4.0, the files are now available in the ProTrack 4.0 format (.p4x), every project has a project card in a new layout, and the analysis sheet has been recalculated. Find details about the updates in the *Updates* sheet of the accompanying Excel file.

Download the latest version here: 
https://github.com/mariovanhoucke/DSLIB-Dynamic-Scheduling-Empirical-Project-Library/releases/latest

## Websites

- OR-AS data webpage: https://www.or-as.be/research/data
- University data webpage:  https://www.projectmanagement.ugent.be/research/data (including artificial and empirical projects)

---

## Best Known Solutions

Not applicable for this dataset.

---


## Interested in More?

- Books on project management: https://www.or-as.be/books  
- OR&S Research page: https://www.or-as.be/research/
- Free short articles: https://medium.com/@mario.vanhoucke  

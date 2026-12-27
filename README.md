# SAP ABAP – Smart Material Migration Framework

A batch-based material master data migration solution developed using **SAP ABAP and SAP S/4HANA**.

The framework automates the process of uploading material data from CSV or TXT files, validating the information, storing it temporarily, creating or updating material master records using SAP BAPIs, and tracking the complete migration process through database tables and ALV reports.

---

## 1. Project Overview

In an organization, material master data is one of the most important types of information maintained in SAP.

A material master record contains information such as:

- Material Number
- Industry Sector
- Material Type
- Material Description
- Base Unit of Measure
- Material Group
- Custom Business Information

When an organization moves from an old system to SAP S/4HANA, it may need to migrate hundreds or thousands of material records.

Manually creating every material through transaction MM01 is time-consuming and increases the possibility of errors.

This project provides an automated solution for that process.

Users can upload material information through a CSV/TXT file, validate it, store it in staging tables, and process the records using the standard SAP BAPI `BAPI_MATERIAL_SAVEDATA`.

The framework also maintains batch-level information and record-level logs so users can track which materials were successfully processed and which encountered errors.

### What does this project do?

1. Uploads material data from a local CSV/TXT file.
2. Supports comma-separated and tab-separated input.
3. Handles files with or without a valid column-header row.
4. Validates uploaded records before saving them to staging.
5. Rejects the complete upload if any data row fails the upload validation.
6. Stores valid uploaded records in custom staging tables.
7. Supports test-run and actual migration modes.
8. Creates or updates material master records using `BAPI_MATERIAL_SAVEDATA`.
9. Handles custom material fields through BAPI extension structures.
10. Stores processing messages and migration status.
11. Displays migration results using ALV reporting.

---

## 2. Business Problem

Consider a company that needs to migrate 1,000 material records into SAP S/4HANA.

Without an automated migration framework, users may have to:

- Open SAP transaction MM01.
- Enter material information manually.
- Select the appropriate material type and industry sector.
- Maintain descriptions and other material details.
- Repeat the process for every material.
- Check each record individually to identify errors.

This process takes considerable time and makes it difficult to monitor migration progress.

### Solution provided by this project

The Smart Material Migration Framework automates the process.

Instead of creating materials one by one, users prepare a file containing material information and upload it into SAP.

The framework validates the records, stores them in staging, processes them through a standard SAP BAPI, and generates a detailed migration report.

---

## 3. Project Architecture

The project follows a structured migration approach.

The entire process is divided into five major stages:

| Stage | Description |
|---|---|
| File Upload | Read material data from a CSV/TXT file. |
| Validation | Check the uploaded records for errors. |
| Staging | Store validated records temporarily in SAP custom tables. |
| Migration | Create or update material master records using the BAPI. |
| Reporting | Display processing results and migration messages through ALV. |

### Overall Migration Flow

```text
              CSV / TXT FILE
                     |
                     v
              FILE UPLOAD
                     |
                     v
             DATA VALIDATION
                     |
             +-------+-------+
             |               |
          Invalid           Valid
             |               |
             v               v
        Reject File      BATCH CREATION
                             |
                             v
                       STAGING TABLE
                             |
                             v
                    PROCESS MIGRATION
                             |
                             v
                  BAPI_MATERIAL_SAVEDATA
                             |
                             v
                    SAP MATERIAL MASTER
                             |
                             v
                      LOG TABLE
                             |
                             v
                       ALV REPORT
```

**Important:** Uploading a file and processing a migration batch are separate operations. Uploading records into staging does not automatically create material master records.

---

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| SAP ABAP | Main programming language |
| SAP S/4HANA | Target ERP system |
| SAP GUI | Development and execution environment |
| ABAP Dictionary (SE11) | Creation of custom tables and structures |
| BAPI | Standard SAP interface for material creation and updates |
| `BAPI_MATERIAL_SAVEDATA` | Creates or updates material master data |
| `GUI_UPLOAD` | Reads the local input file |
| BAPI Extension Structures | Transfers custom material fields |
| ALV | Displays migration results |
| Internal Tables | Stores and processes records during program execution |
| Database Tables | Maintains batches, staging records, and logs |

---

## 5. Project Objects

### 5.1 ABAP Report

**Program Name:** `ZPRGMM_MATERIAL_MIGRATION`

This is the main executable report.

It controls the complete migration process, including:

- File selection and upload
- Data validation
- Batch creation
- Staging record insertion
- Material migration
- BAPI response handling
- Database updates
- ALV reporting

The framework is implemented in a single report program using modular ABAP processing routines.

### 5.2 Custom Database Tables

The project uses three main custom database tables.

#### A. ZMM_MIG_HEADER – Batch Header Table

This table stores information about each uploaded migration batch.

Think of it as the summary or identity card of an upload.

It stores information such as:

- Batch ID
- Uploaded file path
- Total record count
- Successful record count
- Error record count
- User who uploaded the file
- Creation date and time
- Batch processing status

**Example:**

| Batch ID | Total | Success | Errors | Status |
|---|---:|---:|---:|---|
| BATCH001 | 30 | 30 | 0 | S |
| BATCH002 | 30 | 28 | 2 | E |

Each upload gets its own unique batch ID.

#### B. ZMM_MIG_STG – Staging Table

STG stands for Staging.

A staging table is a temporary storage area where uploaded data is maintained before it is transferred into the actual SAP material master.

It stores the material records along with batch and processing information.

Important fields include:

- Batch ID
- Row Number
- Material Number
- Industry Sector
- Material Type
- Material Description
- Base Unit of Measure
- Material Group
- Legacy System
- Material Category
- Processing Status
- Number of Attempts
- Creation Date
- Created By

**Example:**

| Material No. | Material Type | Description | Status |
|---|---|---|---|
| PMAT101 | FERT | Finished Product | S |
| PMAT102 | ROH | Raw Material | S |
| PMAT103 | HALB | Semi Finished | S |

The staging table helps separate uploaded data from actual SAP material master records.

#### C. ZMM_MIG_LOG – Migration Log Table

This table maintains detailed information about the processing of individual material records.

Whenever the BAPI returns messages, the framework stores relevant information in this table.

It captures:

- Batch ID
- Row Number
- Counter
- Message Type
- Message Class
- Message Number
- Processing Message
- Created On
- Time
- User Name
- Attempts

For example, if a material is successfully created, the BAPI may return a success message.

If a material cannot be created because of invalid information, the corresponding error message is stored in the log table.

This makes troubleshooting easier.

### Relationship Between the Three Tables

```text
          ZMM_MIG_HEADER
          (Batch Details)
                 |
                 | Batch ID
                 |
                 v
           ZMM_MIG_STG
        (Uploaded Materials)
                 |
                 | Batch ID + Row Number
                 |
                 v
           ZMM_MIG_LOG
        (Processing Messages)
```

---

## 6. Input File Format

The framework accepts material information through a CSV or TXT file.

### Sample Input (Tab-Separated)

The framework accepts tab-delimited TXT files. Each column is separated by a TAB character.

```text
MATNR	MBRSH	MTART	MAKTX	MEINS	MATKL	ZZSYSTEM	ZZMTYPE
10000004	M	FERT	Finished Product	EA	1	SYS	A
10000005	M	ROH	Raw Material	KG	2	SYS	B
10000006	M	HALB	Semi Finished	EA	3	ERP	A
```

**Column descriptions:**

| Column | Description |
|---|---|
| MATNR | Material Number |
| MBRSH | Industry Sector |
| MTART | Material Type |
| MAKTX | Material Description |
| MEINS | Base Unit of Measure |
| MATKL | Material Group |
| ZZSYSTEM | Legacy System |
| ZZMTYPE | Material Category |

**File format:** `.txt` (TAB-delimited)

**Header handling:**
- The file can contain the column names as its first row.
- The file can also contain only material records without a header.
- If a valid header is present, it is skipped during processing.
- The header row is never inserted into the staging table.
- Data rows must follow the same tab-separated format.

### File Handling Features

- Supports tab-separated data.
- Can process files with or without a column-header row.
- Recognizes a valid header and skips it during data processing.
- Does not store the column-header row in the staging table.
- Checks the expected number of columns.
- Validates required information before accepting the upload.
- Rejects the complete file if an actual data record fails upload validation.

**Important:** The file's column-header row is different from the database batch header stored in `ZMM_MIG_HEADER`.

---

## 7. Upload Validation and Staging

After selecting the input file, the user chooses the upload option.

The framework reads the file and validates the uploaded material records.

Examples of validation checks include:

- Checking whether required fields are available.
- Checking the expected number of columns.
- Identifying duplicate material numbers within the upload.
- Checking whether the material number can be converted into the required SAP format.
- Identifying invalid or incomplete records.

### All-or-Nothing Upload Approach

The framework follows an all-or-nothing approach during the upload stage.

For example, consider a file containing 10 material records.

If all 10 records pass upload validation, the framework creates a batch and inserts the records into the staging table.

If even one actual data record fails validation, the entire upload is rejected.

In that case:

- No batch header is created.
- No staging records are inserted.
- The user must correct the input file and upload it again.

This prevents partially uploaded batches.

### Why use a Staging Table?

The staging table separates file uploading from actual material creation.

It allows the framework to:

- Store uploaded data before migration.
- Process records batch by batch.
- Maintain individual processing statuses.
- Track failed records.
- Review migration information without directly modifying material master data during upload.

---

## 8. Material Migration Using BAPI

The central component of this project is:

`BAPI_MATERIAL_SAVEDATA`

A BAPI stands for Business Application Programming Interface.

In simple words, a BAPI is a standard SAP-provided interface that allows external applications or ABAP programs to perform business operations in SAP through a defined interface.

Instead of directly inserting records into SAP standard material tables, this project uses the standard material BAPI.

### Why use BAPI_MATERIAL_SAVEDATA?

The BAPI supports creating new material master records and changing existing material master records.

It allows the program to pass material information through structured parameters.

The project uses structures such as:

| Structure | Purpose |
|---|---|
| BAPIMATHEAD | Contains general material information |
| BAPI_MARA | Contains general material master data |
| BAPI_MARAX | Indicates which material fields should be updated |
| BAPI_MAKT | Contains material description information |
| BAPIRET2 | Returns processing messages |

### Processing Steps

1. Read a material record from the staging table.
2. Move its information into the appropriate BAPI structures.
3. Prepare the required X structures to identify fields being maintained.
4. Call `BAPI_MATERIAL_SAVEDATA`.
5. Read the returned messages.
6. Determine whether processing was successful or unsuccessful.
7. Commit successful actual processing or roll back unsuccessful processing.
8. Update the staging record and migration log.
9. Continue with the next material.

The BAPI response is important because it tells the program what happened during material creation or modification.

---

## 9. Custom Fields Using BAPI Extension Structures

Apart from standard material fields, this project also maintains custom material information.

The custom fields used are:

- `ZZSYSTEM` – Legacy System
- `ZZMTYPE` – Material Category

These fields are part of the custom material data model.

Since they are custom fields, they are transferred through BAPI extension structures.

The project uses:

- `BAPI_TE_MARA`
- `BAPI_TE_MARAX`

### Why are Extension Structures Required?

The standard BAPI structures contain standard SAP fields.

When we want to pass additional custom fields that are not part of the normal BAPI interface, extension structures are used.

In this project:

- `BAPI_TE_MARA` carries the custom field values.
- `BAPI_TE_MARAX` indicates which custom fields should be updated.

This allows the custom material information to be maintained along with the standard material data.

---

## 10. Test Run and Actual Run

One important feature of the framework is the availability of two processing modes.

### A. Test Run

A test run allows users to check whether material migration is likely to succeed without permanently creating or changing material master records.

In this mode:

1. The program reads records from staging.
2. It calls the material BAPI.
3. It checks the returned messages.
4. It evaluates whether the records can be processed.
5. It rolls back the material changes instead of committing them.
6. It records the test-processing results.

The test run is useful for identifying errors before performing the actual migration.

**Example:** If a batch contains 30 records and all 30 pass the test, the result can show 30 successful test records and zero failed records.

These are test results, not proof that 30 new material records were permanently created.

### B. Actual Run

The actual run performs the real migration.

In this mode:

1. The program reads the selected batch.
2. It processes the material records through the BAPI.
3. It evaluates the BAPI response.
4. Successful records are committed.
5. Failed records are handled according to the returned errors.
6. The staging and log information is updated.
7. The batch summary is updated.

After successful actual processing, the material records can be verified in SAP using transaction MM03.

### Difference Between Test Run and Actual Run

| Test Run | Actual Run |
|---|---|
| Used for checking migration feasibility | Used for real migration |
| BAPI is executed | BAPI is executed |
| Material changes are rolled back | Successful material changes are committed |
| No permanent material creation or update | Material master records are created or updated |
| Test results are recorded | Actual processing results are recorded |

---

## 11. Error Handling and Migration Logs

A migration process should not simply tell the user that it failed.

It should also explain why it failed.

The framework captures messages returned by the BAPI and stores them in `ZMM_MIG_LOG`.

For example, errors may occur because:

- A material type is invalid.
- A required field is missing.
- A material group is not permitted.
- A material cannot be maintained for the requested operation.
- Required organizational or view information is unavailable.

The framework stores the message type, message class, message number, and message text.

This makes it easier to identify the reason for a failed record.

### Common Message Types

| Message Type | Meaning |
|---|---|
| S | Success |
| E | Error |
| W | Warning |
| I | Information |
| A | Termination message |

The framework uses processing statuses to distinguish records that are new, test-processed, successfully migrated, or failed.

| Status | Meaning |
|---|---|
| N | New / Not yet processed |
| T | Successfully processed in test mode |
| S | Successfully migrated in actual mode |
| E | Processing error |

The log table also maintains attempt information, which helps track repeated processing.

---

## 12. ALV Reporting

ALV stands for ABAP List Viewer.

It is a standard SAP reporting technology used to display data in a structured and user-friendly format.

This project uses ALV to display migration results.

Users can review:

- Batch ID
- Row number
- Material number
- Processing status
- Processing message

The ALV report provides a record-level view of the migration.

Instead of checking individual database records manually, users can view the migration results in one report.

---

## 13. Project Execution – Step by Step

The following steps describe how a user operates the framework.

### Step 1: Open the Migration Program

Execute the report:

`ZPRGMM_MATERIAL_MIGRATION`

The selection screen provides the migration options.

### Step 2: Select the Input File

Choose the CSV/TXT file containing the material records.

### Step 3: Upload CSV to Staging

Select the upload option.

The program reads and validates the file.

If validation succeeds, it generates a unique batch ID and stores the records in the staging table.

### Step 4: Select a Batch ID

Enter the batch ID generated during the upload.

The batch ID identifies the specific group of material records that should be processed.

### Step 5: Perform a Test Run

Select the test-run checkbox and choose the process migration option.

The framework executes the BAPI, evaluates its messages, and rolls back material changes.

### Step 6: Perform the Actual Migration

After reviewing the test results and correcting any problems, execute the actual migration.

The framework processes the selected batch and commits successful material changes.

### Step 7: Display Migration Results

Select the display migration results option.

The framework displays the processing results through ALV.

### Step 8: Verify Material Master Records

Use transaction MM03 to verify the created or updated material master records.

---

## 14. Screenshots and Execution Evidence

The following screenshots demonstrate the framework's execution.

### A. Selection Screen and File Selection

The selection screen provides the options for uploading files, processing migration batches, and displaying results.

![Selection Screen](screenshots/01-selection-screen.png)

![CSV File Selection](screenshots/02-csv-file-selection.png)

### B. Test Run – Upload to Staging

These screenshots demonstrate the input and output of the staging upload process.

![Test Upload Input](screenshots/03-test-upload-staging-input.png)

![Test Upload Output](screenshots/04-test-upload-staging-output.png)

### C. Test Run – Material Migration

These screenshots demonstrate the batch-processing options and test-run results.

![Test Migration Input](screenshots/05-test-migration-processing-input.png)

![Test Migration Output](screenshots/06-test-migration-processing-output.png)

### D. Test Run – Migration Results

The results can be displayed using the migration reporting option.

![Test Results Input](screenshots/07-test-display-results-input.png)

![Test Results Output](screenshots/08-test-display-results-output.png)

### E. Actual Material Migration

These screenshots demonstrate the actual migration process.

![Actual Migration Input](screenshots/09-actual-migration-processing-input.png)

![Actual Migration Output](screenshots/10-actual-migration-processing-output.png)

### F. Actual Migration Results

The ALV report displays the final processing status and messages for the actual migration.

![Actual Results Input](screenshots/11-actual-display-results-input.png)

![Actual Results Output](screenshots/12-actual-display-results-output.png)

### G. Material Master Verification

The following screenshots show material master records verified in SAP.

![Material Master Display 1](screenshots/13-material-master-display-01.png)

![Material Master Display 2](screenshots/14-material-master-display-02.png)

### H. Database Verification

The custom database tables provide a persistent record of the migration process.

**Batch Header Table – ZMM_MIG_HEADER**

![Migration Header Table](screenshots/15-migration-header-table.png)

**Migration Log Table – ZMM_MIG_LOG**

![Migration Log Table](screenshots/16-migration-log-table.png)

**Staging Table – ZMM_MIG_STG**

![Migration Staging Table](screenshots/17-migration-staging-table.png)

---

## 15. SAP Transactions Used

| Transaction | Purpose |
|---|---|
| SE38 | Create, edit, and execute the ABAP report |
| SE11 | Create and maintain custom database tables and structures |
| SE16N | View custom table records |
| SE37 | Display and test function modules/BAPIs |
| MM01 | Create material master records manually for verification or comparison |
| MM02 | Change material master records |
| MM03 | Display and verify material master records |

---

## 16. Key Features

- **Automated File Upload:** Reads material information from CSV/TXT files.
- **Flexible File Format:** Supports comma-separated and tab-separated records.
- **Header Handling:** Supports files with or without a valid column-header row.
- **Data Validation:** Checks uploaded records before staging.
- **All-or-Nothing Upload:** Rejects the entire file if any data record fails upload validation.
- **Batch Processing:** Assigns a unique batch ID to each successful upload.
- **Staging Mechanism:** Separates uploaded data from actual material creation.
- **Test Migration:** Checks BAPI processing without permanently committing material changes.
- **Actual Migration:** Creates or updates material master records.
- **Custom Field Support:** Transfers custom material fields using BAPI extension structures.
- **Error Logging:** Maintains detailed processing messages.
- **Attempt Tracking:** Maintains the number of processing attempts.
- **ALV Reporting:** Displays record-level migration results.
- **Database Tracking:** Maintains batch, staging, and log information.

---

## 17. Learning Outcomes

While developing this project, I worked with several important SAP ABAP concepts:

- ABAP report programming
- Modularization using FORM routines
- Internal tables and work areas
- File handling using `GUI_UPLOAD`
- CSV and tab-delimited file processing
- Data validation and duplicate checking
- Custom database table creation
- Open SQL operations
- SAP BAPI integration
- `BAPI_MATERIAL_SAVEDATA`
- BAPI extension structures
- `BAPI_TE_MARA` and `BAPI_TE_MARAX`
- BAPI return-message handling
- Transaction handling using COMMIT and ROLLBACK
- Test-run and actual-run processing
- Database logging
- ALV reporting

---

## 18. Future Enhancements

The framework can be extended with additional enterprise-level capabilities, such as:

- Downloadable error reports for failed records.
- Reprocessing of failed material records.
- Validation against existing SAP material master records.
- Improved batch comparison and reconciliation.
- Detailed migration statistics and dashboard reporting.
- Configurable validation rules.
- Enhanced authorization and audit controls.
- Support for additional material master views and organizational data.

---

## 19. Important Notes

- This project is developed for learning and demonstration purposes in an SAP S/4HANA environment.
- The target SAP system must have the required custom tables, structures, data elements, and custom material fields configured.
- The custom fields `ZZSYSTEM` and `ZZMTYPE` must be available and correctly configured for BAPI extension processing.
- The standard BAPI and the relevant SAP configuration determine whether a material can be created or updated.
- The screenshots represent execution in the development environment.
- The ABAP source code alone does not automatically create the required DDIC objects or system configuration.

---

## 20. Conclusion

The **Smart Material Migration Framework** demonstrates how SAP ABAP can be used to automate material master data migration in a structured and controlled manner.

By combining file handling, data validation, staging tables, standard SAP BAPIs, custom extension structures, database logging, and ALV reporting, the framework provides a complete flow for managing material migration.

The main objective is not only to create material master records but also to make the migration process traceable, easier to monitor, and easier to troubleshoot.

**Developed using SAP ABAP | SAP S/4HANA | BAPI | ALV | Custom Database Tables**

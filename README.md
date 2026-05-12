# Hospital Medical Records System - Database Design

A comprehensive and fully normalized relational database system designed for hospital management. This project includes an Enhanced Entity-Relationship (EER) model, physical database implementation, and advanced T-SQL programmable objects to ensure strict data integrity.

## 🛠 Tech Stack
* **Database Management System:** Microsoft SQL Server
* **Language:** T-SQL
* **Modeling:** Enhanced Entity-Relationship (EER) Diagrams

## 📂 Repository Contents
* `HospitalDB_Full_Script.sql`: Complete database schema, including all tables, primary/foreign keys, and triggers.
* `EER_Diyagram.pdf`: Conceptual design of the database architecture.
* `Proposal.pdf`: Detailed documentation of the design decisions, normalized structures, and problem-solving approaches.

## 🚀 Key Technical Highlights & Solutions

During the development of this physical schema, several advanced database design principles were applied:

### 1. Handling Many-to-Many (M:N) Relationships
Resolved complex M:N relationships (e.g., multiple doctors in a single surgery, treatments covering multiple diagnoses) by implementing **Junction Tables** (`SURGERY_DOCTOR` and `TREATMENT_DIAGNOSIS`) with Composite Primary Keys to prevent data redundancy and ensure referential integrity.

### 2. Normalization & Transitive Dependency Removal
Optimized the schema by removing the direct link between the `APPOINTMENT` and `DEPARTMENT` tables. Appointments are now strictly linked to the `DOCTOR` table, and department data is accessed via `JOIN` operations, adhering to normal forms and preventing update anomalies.

### 3. Data Integrity via Triggers
* **Date Validation (`trg_DateCheck`):** A database-level trigger on the `ADMISSION` table that automatically performs a `ROLLBACK` if a patient's discharge date is entered as earlier than their admission date.
* **Double-Booking Prevention (`trg_PatientAppointmentConflict`):** A control mechanism on the `APPOINTMENT` table that blocks `INSERT` operations if the patient already has an active appointment at the exact same date and time.

## 🔍 Sample Advanced Query
*Identifying at-risk patient groups (Patients aged 50 and older) by retrieving their specific lab test results:*

```sql
SELECT 
    P.FirstName, 
    P.LastName, 
    DATEDIFF(YEAR, P.DateOfBirth, GETDATE()) AS Age, 
    LT.TestName, 
    PTR.ResultValue AS TestResult, 
    PTR.RequestDate
FROM PATIENT P
INNER JOIN PATIENT_TEST_RESULT PTR ON P.PatientID = PTR.PatientID
INNER JOIN LAB_TEST LT ON PTR.TestID = LT.TestID
WHERE DATEDIFF(YEAR, P.DateOfBirth, GETDATE()) >= 50
ORDER BY PTR.RequestDate DESC;

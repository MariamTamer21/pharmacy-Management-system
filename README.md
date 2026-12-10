# Pharmacy Management System

Database System 2 (IST207) group project, Faculty of Management, Economic and Business Technology, Egyptian Russian University. A relational database for a pharmacy: patients place orders, doctors write prescriptions, employees process the orders, suppliers supply drugs and drug companies manufacture them.

The full report is in [Pharmacy_Management_System.pdf](Pharmacy_Management_System.pdf): requirements, business rules, ERD, schema mapping and the complete SQL script. The ERD is also here as [project3.jpg](project3.jpg).

## Database design

Two schemas, `pharmacy` and `patient`, with 17 tables in T-SQL (SQL Server), plus an audit table created for the triggers.

### People: one supertype, four subtypes

`pharmacy_person` holds the attributes every person shares (first name, last name, email); age and gender were added later with `ALTER TABLE`. The multi-valued attributes are kept in their own tables, `pharmacy_person_address` and `pharmacy_person_phone`, one row per value.

Each role is a subtype that points back to the person:

| Table | Own attributes |
| --- | --- |
| `pharmacy_employee` | salary, performance, date of hiring |
| `pharmacy_doctor` | specialization, salary |
| `patient_patient` | medical history, insurance provider |
| `pharmacy_supplier` | product offerings |

### Orders, bills and prescriptions

- `patient_orders` - order date, total price and status, belonging to one patient.
- `pharmacy_employee_order` - which employee accepts which order (many-to-many between employees and orders).
- `patient_bill` - one bill per order: discounts, total amount and payment method.
- `patient_prescription` - SSN and prescription date, linking a patient to the doctor who prescribed it.
- `patient_insurance` - the provider that covers a patient's prescriptions.

### Drugs, inventory and suppliers

- `pharmacy_drug` - drug name, description and unit price.
- `pharmacy_drug_company` - which company manufactures which drug.
- `pharmacy_inventory` - quantity and expiry date, linked to drugs through `pharmacy_inventory_drug`.
- `supplier_drug` - which supplier supplies which drug.

## SQL it demonstrates

- **DDL**: `CREATE DATABASE` and two `CREATE SCHEMA` statements, tables with primary and foreign keys, multi-valued attributes resolved into separate tables, a supertype/subtype mapping, and `ALTER TABLE` to add columns.
- **DML**: `INSERT` statements that populate every table and `UPDATE` statements.
- **Queries**: joins across three and four tables (patients with their insurance provider, the revenue of the orders each employee processes, prescription counts per doctor, discounts per employee), aggregate functions (`COUNT`, `SUM`, `AVG`) with `GROUP BY`, `DISTINCT`, and column aliases.
- **Views**: `drug_info`, `prescription_details`, `inventory_info` and `supplier_info`.
- **Stored procedures**: `AddPharmacyPerson`, `uspGetDoctorsBySpecialization`, `uspUpdateEmployeeSalary` and `uspGetOrdersByPatient`.
- **Triggers**: an `auditing_drugs` table with `add_drugs` and `delete_drugs` triggers that log inserts and deletes on `pharmacy_drug`.

## Team

Group 6, "Team Drop Database": Alhosna Ezzat Elshenawy, Mariam Tamer Mohammed, Eriny Daood Zakaria, Mariem Hany Monir, Ahmed Ebrahim Ahmed. Supervised by Lecturer Assistant Reham Abdallah and Doctor Ghada Nabil.

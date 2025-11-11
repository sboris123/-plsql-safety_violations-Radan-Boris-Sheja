
Construction Workers Safety Management System
Overview
This Oracle Database system manages construction worker safety records and equipment authorization. It includes a table for storing worker information with safety ratings and violations, along with a stored procedure to determine equipment operation eligibility based on experience and safety compliance.

Database Schema
Tables
construction_workers: Stores worker information and safety data

worker_id (NUMBER) - Primary key

worker_name (VARCHAR2(50)) - Worker's name

safety_rating (VARCHAR2(20)) - Safety performance rating ('excellent', 'good', 'poor')

violations (SAFETY_VIOLATIONS) - Nested table of safety violations

Types
safety_violations: Collection type storing violation descriptions as VARCHAR2(40)

Installation
Create the collection type:


create or replace type safety_violations as table of varchar2(40);
/
--Create the construction_workers table:

create table construction_workers (
    worker_id number primary key,
    worker_name varchar2(50),
    safety_rating varchar2(20),
    violations safety_violations
) nested table violations store as worker_violations;
/
<img width="959" height="502" alt="create table" src="https://github.com/user-attachments/assets/8daf9cae-b0fd-4d41-b7ac-c054b32c452b" />

Insert sample data:


insert into construction_workers values(01,'RADAN','excellent',safety_violations());
insert into construction_workers values(02,'BORIS','poor',safety_violations('no_helmet','no_harness','improper_scaffolding'));
insert into construction_workers values(03,'SHEJA','good',safety_violations());
insert into construction_workers values(04,'BENON','poor',safety_violations('unsafe_equipment','electrical_hazard'));
insert into construction_workers values(05,'NGENZI','poor',safety_violations('no_safety_glasses'));
/

<img width="959" height="484" alt="insert record" src="https://github.com/user-attachments/assets/db4c379f-2610-43f7-9c91-5313a241a696" />

-- Run the entire procedure creation code provided
Usage
View All Workers
sql
select * from construction_workers;

<img width="953" height="505" alt="select table" src="https://github.com/user-attachments/assets/46c90cb8-2b98-463a-82ae-c55a817ccd3b" />

begin
    equipment_authorization(p_worker_id => 04, p_experience_years => 3);
end;
/
Procedure Parameters
p_worker_id (IN): The ID of the worker to check

p_experience_years (IN): Number of years of experience the worker has

Authorization Logic
The system evaluates equipment authorization based on:

Experience Requirement: Workers must have at least 1 year of experience

Safety Rating: Workers with 'poor' safety ratings are denied authorization

Violation Display: If authorization is denied due to poor safety rating, all recorded violations are displayed

Possible Outputs
Authorization Granted: Worker meets both experience and safety requirements

Experience Denial: Worker has less than 1 year of experience

Safety Denial: Worker has 'poor' safety rating (with violation details)

Sample Data
The system comes pre-loaded with 5 workers:

Worker ID	Name	Safety Rating	Violations
01	RADAN	excellent	None
02	BORIS	poor	no_helmet, no_harness, improper_scaffolding
03	SHEJA	good	None
04	BENON	poor	unsafe_equipment, electrical_hazard
05	NGENZI	poor	no_safety_glasses
Error Handling
The procedure includes comprehensive error handling for:

Non-existent worker IDs

General database errors

Null or missing data

Maintenance
Adding New Workers
sql
insert into construction_workers values(
    worker_id, 
    'WORKER_NAME', 
    'safety_rating', 
    safety_violations('violation1', 'violation2', ...)
);
Updating Violations
Use standard SQL UPDATE statements to modify worker safety records as needed.

Dependencies
Oracle Database 11g or later

PL/SQL support

DBMS_OUTPUT privileges for viewing procedure results
<img width="959" height="503" alt="create procedure" src="https://github.com/user-attachments/assets/a265f6b8-4d36-42c9-b88a-b1a1f63301e7" />
<img width="959" height="505" alt="create procedure 1" src="https://github.com/user-attachments/assets/3bc5053a-04c6-43e3-aceb-a5e0bc758d5b" />
<img width="959" height="505" alt="create procedure 2" src="https://github.com/user-attachments/assets/537f624e-9dd7-40ac-80b6-e41bef90f988" />
<img width="959" height="505" alt="call procedure" src="https://github.com/user-attachments/assets/1d6b3f1e-4463-4a18-9d6c-2d92b0087d2a" />



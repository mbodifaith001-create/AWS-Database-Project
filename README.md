# AWS RDS Database Deployment and SQL Management

## Project Overview
This project demonstrates how to design and deploy a fully managed relational database using Amazon RDS (Aurora/MySQL) on AWS. It covers setting up secure database connectivity from an Amazon EC2 Linux instance, designing relational database tables, inserting sample datasets, and executing SQL joins.

## Project Architecture
## Technologies Used
* **Cloud & Database:** AWS RDS, Amazon Aurora / MySQL, AWS VPC, Security Groups
* **Compute & OS:** Amazon EC2 (Amazon Linux), Linux, SSH
* **Querying & Tools:** MariaDB Client, SQL

## Implementation Steps

### 1. Provision Amazon RDS
* Created an Amazon Aurora/MySQL database in the Lab VPC using a `db.t3.micro` instance.
* Configured General Purpose SSD Storage and assigned dedicated Security Groups.

### 2. Configure Connectivity & Access
* Updated Security Group rules to allow EC2-to-RDS communication.
* Connected to the Linux EC2 instance using SSH and installed the MariaDB client:
  ```bash
  sudo yum install mariadb -y
  mysql -u admin -p -h <RDS-Endpoint>
  CREATE DATABASE student_records;
USE student_records;

CREATE TABLE RESTART (
    StudentID INT PRIMARY KEY,
    StudentName VARCHAR(100),
    RestartCity VARCHAR(100),
    GraduationDate DATETIME
);

CREATE TABLE CLOUD_PRACTITIONER (
    StudentID INT,
    CertificationDate DATE,
    FOREIGN KEY (StudentID) REFERENCES RESTART(StudentID)
);
SELECT

    R.StudentID,
    R.StudentName,
    C.CertificationDate
    
FROM RESTART R

INNER JOIN CLOUD_PRACTITIONER C

MBODI FAITH FELIX;

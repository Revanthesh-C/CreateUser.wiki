**# Create User API using Node, express, typescript and minio**

## Database related Information

**CREATE DATABASE USERS;**  

**Create a table personal_info, educational_info, preferences in the user database. Here is a sample create table statement**  
<CREATE TABLE IF NOT EXISTS personal_info (
    name varchar(20) NOT NULL,  
    mobile TEXT NOT NULL,  
    address TEXT NOT NULL,  
    name TEXT NOT NULL,   
    id_type TEXT CHECK(id IN ('AADHAAR','PAN','VOTER_ID','DL')) NOT NULL,  
    id_number text PRIMARY KEY,  
    DOB date NOT NULL,  
    gender char(1) NOT NULL,  
    pincode char(6) NOT NULL,  
    description text
    );>  

<CREATE TABLE IF NOT EXISTS educational_info (  
    highest_qualification TEXT check(highest_qualification IN ('10','12','UG','PG')) NOT NULL,  
    certificate URL NOT NULL  
    );>    
<CREATE TABLE IF NOT EXISTS preferences (  
    job_type TEXT check(job_type IN ('intern', 'full_time', 'part_time')),  
    location 
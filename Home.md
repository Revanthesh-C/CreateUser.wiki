### **# Creating an API using Node, express, typescript and minio**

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
    gender char(1) CHECK(gender IN ('M','F','T')),  
    pincode char(6) NOT NULL,  
    description text
    );>  

<CREATE TABLE IF NOT EXISTS educational_info (  
    highest_qualification TEXT check(highest_qualification IN ('10','12','UG','PG')) NOT NULL,  
    certificate URL NOT NULL  
    );>    
<CREATE TABLE IF NOT EXISTS preferences (  
    job_type TEXT check(job_type IN ('intern', 'full_time', 'part_time')),  
    location TEXT NOT NULL ));>  


## API related information
Creating a project in node.js using "**typescript**" with clear separation of the code interacting with the database and the code which is exposed as the REST endpoints.
Create the following APIs

CREATE a record in the personal_info table using the API. The API should take a JSON body as input.
**POST /v1/personal_info**  
CREATE a record in the educational_info table using the API. The API should take a JSON body as input.  
**POST /v1/educational_info**    
CREATE a record in the preferences table using the API. The API should take a JSON body as input.
**POST /v1/preferences**   
Responses should be sent with proper status codes.    
Following standard directory structure practices for the node.js.  
Using express router for node.js.  

## Uploading a file into PSQL DB  
The Certificate field of the educational_qualification has to be a file which is to be uploaded in formats like .jpg,.jpeg,.pdf or .png. This file should be stored on the MinIO platform and the path of the file in MinIO has to be passed as an URL to the 'certificate' field of the 'educational_qualification'and file size should be <= 5Mb 

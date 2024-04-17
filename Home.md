### **# "CREATE USER" API using Node, express, typescript and minio**

## Database related Information
  

# Create a table user    
  **FIELDS**    ---                           **DATATYPE (conditions)**
1. unique_id       ---                        int<min:3, max:5> PRIMARY KEY     
2. name               ---                     varchar<min:3 max:20> NOT NULL      
3. mobile              ---                    varchar<'+91', 'mobile_num'>  NOT NULL   
4. date_of_birth          ---                 date<'yyyy-mm-dd'>  NOT NULL  
5. address                   ---              varchar<min:8 max:25> NOT NULL  
6. id_type                  ---               varchar<'AADHAAR'/'PAN'/'VOTERID'/'DRIVING LICENCE'> NOT NULL   
7. id_number                ---               varchar<min:5 max:20> NOT NULL   
8. gender                    ---              varchar<'MALE'/'FEMALE'/'OTHERS'> NOT NULL  
9. location                  ---              char<6> NOT NULL  
10. highest_qualification     ---              varchar<'10','12','UNDERGRADUATE','POSTGRADUATE'> NOT NULL  
11. certificate              ---               varchar<'https://....'> NOT NULL  
12. job_type                ---                varchar<'INTERN'/'FULLTIME'/PART_TIME'>NOT NULL  

## API related information
Creating a project in node.js using "**typescript**" with clear separation of the code interacting with the database and the code which is exposed as the REST endpoints.
Create the following API

**POST /v1/users/create**    
Responses should be sent with proper status codes.    

## RESPONSE STRUCTURE

### STATUS CODE 200:OK  
{
   'successfully created user' : unique_id
}

### STATUS CODE 400:BAD REQUEST
{
   REASON FOR BAD REQUEST}   

### STATUS CODE 500
{
   REPORTING SERVER ERROR/ CONNECTION ERROR}

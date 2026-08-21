**# Step 1: Connecting as SHA_ADMIN:**
<img width="1296" height="141" alt="image" src="https://github.com/user-attachments/assets/b45ce934-d6f7-40fb-8519-9f7cde783ca8" />

**# Step 2: Creating DEPARTMENT table:**
<img width="1308" height="278" alt="image" src="https://github.com/user-attachments/assets/ced4764c-67cf-4d28-9f16-2ac31066f80a" />

**# Step 3: Creating the EMPLOYEE table as the child table:**
<img width="1270" height="361" alt="image" src="https://github.com/user-attachments/assets/e4e4afa6-a5f4-449a-93aa-4978e37887d9" />
**## DEPARTMENT = Parent table**
**## EMPLOYEE   = Child table**

**# Step 4: Inserting data into DEPARTMENT:**
<img width="1276" height="529" alt="image" src="https://github.com/user-attachments/assets/9090f1f4-6555-4075-bf09-829223b33cb0" />
**### Verifying the data created:**
<img width="1268" height="225" alt="image" src="https://github.com/user-attachments/assets/55f117e8-2d98-4b10-982f-4bb4b486656b" />

**# Step 5: Inserting data into EMPLOYEE:**
<img width="1297" height="477" alt="image" src="https://github.com/user-attachments/assets/1614fcaa-ab55-4966-a391-da0749446645" />
<img width="1279" height="520" alt="image" src="https://github.com/user-attachments/assets/fe36abe9-cecf-401e-b24d-554e2c79f88b" />
**### Verifying the inserted data:**
<img width="1309" height="367" alt="image" src="https://github.com/user-attachments/assets/7199d06f-6222-4516-95b0-6926b370bb12" />

**# Step 6: Verifying the Primary Keys and the Foreign Key:**
<img width="1300" height="353" alt="image" src="https://github.com/user-attachments/assets/14165725-3759-45b6-b120-af41eae30338" />
**### P = Primary Key**
**### R = Referential / Foreign Key**

**# Step 7: Proving that the Foreign Key is actually working by inserting an employee with a department that does not exist:**
<img width="1307" height="195" alt="image" src="https://github.com/user-attachments/assets/b467a63c-8bf3-452c-b89e-45ba7bdd0bd5" />

**# Step 8: Checking the current constraint status before disabling them:**
<img width="1304" height="395" alt="image" src="https://github.com/user-attachments/assets/9271f1cc-4410-461a-869b-a884804e8628" />

**# Step 9: Creating the generator script for the spool operation:**
**## At Linux prompt:**
<img width="1312" height="62" alt="image" src="https://github.com/user-attachments/assets/6a02eec1-68bd-4a54-bc21-d8c83e428e68" />
<img width="1308" height="533" alt="image" src="https://github.com/user-attachments/assets/26a79930-0db1-48aa-abe2-b6741fcf4e12" />

**# Step 10: Running the generator script:**
<img width="1231" height="96" alt="image" src="https://github.com/user-attachments/assets/9f56c405-0a49-4d10-85d5-a13f7a8f5370" />
**## Checking the generated file from Linux prompt:**
<img width="1254" height="161" alt="image" src="https://github.com/user-attachments/assets/a8372c2e-7df7-4ef6-a6ff-c5d0d51c37e7" />

**# Step 11: Executing the generated disable script:**
<img width="1299" height="290" alt="image" src="https://github.com/user-attachments/assets/55b1c92d-e9f2-42a7-8a9c-16a02b0ab019" />
<img width="1285" height="236" alt="image" src="https://github.com/user-attachments/assets/2daa75e7-ff07-4f7f-9f0f-25dae1bc0cbd" />

**# Step 12: Verifying that constraints are disabled:**
<img width="1279" height="253" alt="image" src="https://github.com/user-attachments/assets/8d75c51d-ec1b-411c-ae9e-d7274719960f" />
<img width="1299" height="329" alt="image" src="https://github.com/user-attachments/assets/b2962d5d-1b91-4c60-882a-0f02d11a0cac" />

**# Step 13: Proving that the Foreign Key is now disabled:**
**## By trying the same previously invalid insert**
<img width="1264" height="195" alt="image" src="https://github.com/user-attachments/assets/740a9037-34be-4c3c-9fea-79287e942ccd" />
<img width="1310" height="446" alt="image" src="https://github.com/user-attachments/assets/4fa3efb3-fc47-438f-9d78-1923d06c0319" />
**### Before re-enabling the constraints, removing this newly inserted row:**
<img width="1301" height="288" alt="image" src="https://github.com/user-attachments/assets/bd8e11fb-2c35-4471-aa27-e753eb2b67d6" />

**# Step 14: Generating the enable-constraints spool script:**
**## From Linux**:
<img width="1314" height="102" alt="image" src="https://github.com/user-attachments/assets/86f43768-8d73-4f13-bb75-15fc132678c5" />
<img width="1309" height="547" alt="image" src="https://github.com/user-attachments/assets/37ad2cf1-0355-41c7-b50f-2c2fd2c185e1" />

**# Step 15: Generating the enable script:**
<img width="1289" height="148" alt="image" src="https://github.com/user-attachments/assets/51be12e7-7ef1-4b70-ad11-079d03f5d148" />
<img width="1286" height="206" alt="image" src="https://github.com/user-attachments/assets/6411932c-9398-4176-9cb7-2aa5ddd2a78a" />

**# Step 16: Executing the enable script**
<img width="1273" height="364" alt="image" src="https://github.com/user-attachments/assets/4752db68-529e-4719-8ab5-0e15cf3eaece" />
<img width="1314" height="290" alt="image" src="https://github.com/user-attachments/assets/a9a8affc-0433-41d2-ac1b-b8af65ea6ede" />

**# Step 17: Final verification:**
<img width="1292" height="245" alt="image" src="https://github.com/user-attachments/assets/805ae647-02b2-48e5-b499-1b4a8b5e202a" />
<img width="1312" height="338" alt="image" src="https://github.com/user-attachments/assets/35639f42-45af-4f97-b23c-6282af409b58" />
**### ## Verifying the datas:**
<img width="1261" height="336" alt="image" src="https://github.com/user-attachments/assets/908524d0-0a3a-4874-9304-1b2506d2a431" />

**# SO WE HAVE SUCCESSFUULLY COMPLETED THE CREATING,ENABLING,DISABLING AND REENABLING OF THE CONSTRAINTS IN THE CREATED TABLES BY AUTOMATITING THROUGH SPOOL FILES:**
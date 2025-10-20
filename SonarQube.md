# Why SonarQube?
SonarQube was chosen as it was one of the exemplar technologies listed in the specification of the maintenance section of the assignment. Additionally, SonarQube has been talked about briefly throughout course content positioning the team to consider it more thoroughly. If you wish to run sonarqube on your device please follow the tutorial below:

https://www.freecodecamp.org/news/how-to-improve-your-code-quality-with-sonarqube/

Please Note: 
* Skip any steps regarding changing any source code such as configuration files, these edits have been made for you and actually differ from the tutorial.
* Set your sonar_token as an environment variable in your terminal before running the application. 
* The application should just pick up the sonar_token (at least thats how it works on my machine TwT)


***

## Results:

Of the results generated, there were 48 severe issues. Of these 48 issues, 43 were duplicate use of a string literal, mostly in the PopulateDatabase.java script, which ran before each build to clean the database and reinsert values. The remaining 5 were:
* Nested function 4 layers deep
* Random() value generated twice where reuse was possible
* A use of 'var' where 'let' or 'const' should be used
* An inappropriate use of 'void' operator
* Method requiring removal or implementation of the UnsupportedOperationException()

Interestingly, SonarQube found no glaring security issues (which is fantastic), however it did discover 16 security hotspots.

***

## Evaluation:

SonarQube yielded great insight into the maintainability issues present in our application, returning hundreds of recommendations of varying severity. However, the usefulness of some of these insights was at times questionable. The severity of these issues may also be a tad overexaggerated in this system as the reuse of string literals dominated the high-severity issues. SonarQube also offers a time estimate to fix a given issue, this seems to be exaggerated as well, with fixes that would only take a few simple lines of code to be edited is estimated to take 10-45 minutes. Overall, the amount of information given on the project is substantial, complex and valuable enough to easily warrant the use of this tool in the project. Continual runs of this tool over the course of development, such as before every large update, will greatly enhance maintainability in the future. 

***


# Overall Report:
<img width="1449" height="580" alt="image" src="https://github.com/user-attachments/assets/36e03a2c-29ed-40a9-affc-6d09469770e8" />



***

# High Severity Issues (48):
<img width="1270" height="521" alt="image" src="https://github.com/user-attachments/assets/6cf726ae-78c5-47c3-bea0-cf5904024d37" />

<img width="1257" height="487" alt="image" src="https://github.com/user-attachments/assets/859b0365-227b-4127-8dc0-6acbb7590f4e" />

<img width="1249" height="420" alt="image" src="https://github.com/user-attachments/assets/55449f89-090b-4223-ae39-e09ddfeee287" />

<img width="1247" height="427" alt="image" src="https://github.com/user-attachments/assets/93bd99d1-c523-4cc1-92d0-0df5d81cf2c6" />

<img width="1258" height="404" alt="image" src="https://github.com/user-attachments/assets/95f17a6e-88ce-45b8-9747-73aa81af0772" />

<img width="1255" height="238" alt="image" src="https://github.com/user-attachments/assets/3228369e-9815-4276-85c8-f227114277ae" />

<img width="1248" height="263" alt="image" src="https://github.com/user-attachments/assets/fb6ac8cb-420f-4ce3-815b-a0a01617414c" />

<img width="1252" height="246" alt="image" src="https://github.com/user-attachments/assets/bf37b3fe-6b54-446a-8237-1835ed3d79ae" />

<img width="1250" height="234" alt="image" src="https://github.com/user-attachments/assets/e1208176-1d87-4538-a8ab-8051593d98b7" />

<img width="1243" height="226" alt="image" src="https://github.com/user-attachments/assets/025b1288-1f64-479f-a468-3057318f533b" />

<img width="1243" height="226" alt="image" src="https://github.com/user-attachments/assets/da85d442-9e8c-413e-b6de-155829231eb2" />

<img width="1262" height="434" alt="image" src="https://github.com/user-attachments/assets/20c8c2d0-130a-4ae3-9fb9-172730c1c665" />

<img width="1249" height="198" alt="image" src="https://github.com/user-attachments/assets/a6730b39-414d-45d4-ac3c-bf958fcad288" />

<img width="1255" height="445" alt="image" src="https://github.com/user-attachments/assets/fa18248c-6874-4bb8-a832-0a2d9681a988" />

<img width="1256" height="233" alt="image" src="https://github.com/user-attachments/assets/1f8609d5-163b-458b-9b36-7d1f0a6ccb0a" />

<img width="1259" height="496" alt="image" src="https://github.com/user-attachments/assets/5825eab9-b3b7-4f7b-89a0-660fe00bbea0" />

<img width="1259" height="239" alt="image" src="https://github.com/user-attachments/assets/9ba675c9-4b37-4457-ba21-aa1552680002" />

<img width="1253" height="443" alt="image" src="https://github.com/user-attachments/assets/b047f1e4-2a7a-489b-907f-3d33b0abcfa5" />

<img width="1257" height="240" alt="image" src="https://github.com/user-attachments/assets/3c2511ae-e49b-4a33-a859-33746ec6cc31" />

<img width="1247" height="425" alt="image" src="https://github.com/user-attachments/assets/e135953e-f1c5-47ff-842c-ac2f75855f34" />

<img width="1246" height="399" alt="image" src="https://github.com/user-attachments/assets/a3f8e55a-0e22-4893-8190-67a7c2588d5a" />

<img width="1255" height="199" alt="image" src="https://github.com/user-attachments/assets/bc5ea169-67f7-4b83-84f0-a5f8d90e2879" />

<img width="1242" height="429" alt="image" src="https://github.com/user-attachments/assets/863c4bad-fe65-4e8b-b7f8-ecf518009aa8" />

<img width="1245" height="195" alt="image" src="https://github.com/user-attachments/assets/3502b6c0-3430-423a-bcad-1ec9f96c590e" />

<img width="1246" height="424" alt="image" src="https://github.com/user-attachments/assets/ce367d64-9452-404f-88ee-011d5869e216" />

<img width="1245" height="388" alt="image" src="https://github.com/user-attachments/assets/7e3a9adb-60ea-4122-b043-979a00b87ab0" />

<img width="1246" height="389" alt="image" src="https://github.com/user-attachments/assets/8e3727bc-1237-4e7d-bcc8-6cb43f6ab428" />

<img width="1250" height="401" alt="image" src="https://github.com/user-attachments/assets/abd728ef-00d0-4224-b240-1b984f410bd2" />

<img width="1254" height="496" alt="image" src="https://github.com/user-attachments/assets/ec050dd3-b7bb-4eee-93fa-1cc3453c99e2" />

<img width="1260" height="440" alt="image" src="https://github.com/user-attachments/assets/516d5422-4e1e-4ca7-b31d-50fc6680402d" />



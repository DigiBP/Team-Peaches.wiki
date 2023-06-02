In this chapter, the developed features regarding digitalization, automation, and innovation are described.
> Justifications are always written as a blockquote!

# Process 1: Job Advertisement to Shortlist
![1 0_Job_Advertisement_to_Shortlist](https://github.com/DigiBP/Team-Peaches/assets/105595416/59bad130-1aa3-4055-8430-2e6b77c1c64e)


## Trigger for Process 1
The first process is started using Postman. The message contains a draft job advertisement from a previous process that is out of scope in this project. The incoming message from the previous process simulates an approved staff application form. It is a POST command to _https://digibp.herokuapp.com/engine-rest/message_. Body type raw with JSON, the needed code with an example is stored in the code repository.
> Postman is the most easiest way to simulate the prior process that triggers the process in scope of this project.

## Check and specify Job Information
The HR Manager receives the task in the HR-System (Camunda), checks and specifies the job advertisement with its meta data. As soon the task is fulfilled, the following script task "Create ID (Business Key) for Job Advertisement" is triggered.
![Form_1 0_Job_Information](https://github.com/DigiBP/Team-Peaches/assets/105595416/a20f04b4-23e1-46d7-b68e-1dcc4d97e217)
> The project team decided to use a manual task because it allows the responsible HR manager to check the content of a specific job advertisement and defining relevant meta data accordingly (Applicable wage grade, office location, job title, job description).

## Create ID (Business Key) for Job Advertisement
All incoming wage requests and application dossiers need to be mapped to a specific job advertisement. The specific Java Inline Script in Camunda generates automatically a random number as business key for each job advertisement. If completed, the following service task is initialised by the system.
`execution.setVariable("instance_id", Math.floor(Math.random() * 901) + 100);`
> Allows a clear structure and overview over a long time period. 

## Create Folder for Job Advertisement and Application Sheet
This step is managed with Make. A webhook is connected as execution listener to the Camunda workflow engine. As soon a new business key is created, the Make scenario generates by using an HTTP request a new folder for that particular job advertisement on Google drive.
> The automated generation of folders ensures that the folder structure stays consistent in naming and definition.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/5ace9e3d-0d6c-41bd-80dd-b3ffc0e6df90)

## Create Forms for Job Ad and store in Google Drive
This automation is managed by Make. A webhook ist connected as listener regarding newly created job folders. As soon that happens, a specific google forms for the wage request process is generated and stored in Google drive.
> The automated way generating the main parts of the wage grade request forms ensures beside time efficiency that all relevant fields are inserted and that the structure is consistent.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/e2842282-b12c-4b57-806a-8051120a3b06)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/a0e25b15-b050-4785-8b82-1c35124b4bfc)

## Insert Job Information in Google Sheet of all Job Ads
As soon the folder and the forms are in place, the workflow adds the new job ad to the "Published Jobs List" of the company, where all published jobs are listed with all important information and links to folder, form and application.
> An overview of all ongoing job advertisements with links ensures higher efficiency by having a central single point of information for all HR employees.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/5a1c59c7-8af1-474d-ba9a-882eccf3be8d)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/a5094a7a-00c6-4f79-bc68-5653f63d6711)

## Finalize Job Form
Once the job ad overview list is updated, the HR Manager receives a task for finalizing the job form. 
> The manual final check and adaption ensures that each job form is specified to its related job advertisement. A specified (marketing) title can be added, also a suitable picture of the team or the office is possible. Furthermore, the usage of a dynamic/ separate wage request form for each job makes it possible to have all files and forms of a job in one storage folder.

## Post Job Advertisement with link to Google Form
As soon the HR Manager approves the specified job form in the previous task, the workflow, orchestrated by MAKE, posts the job ad with a link to the salary request form.
> The direct link to the salary request form ensures that all interested candidates are guided to the pre-evaluation, that itself enables the mandatory application ID if this pre-evaluation is passed successfully.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/79a4ae55-0e8b-45f8-8072-080c5fc87795)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/d04ae22f-8398-434c-8691-184a79eba84d)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/5e61ab5d-5d66-446a-8885-0b2dc7ae4281)

## Review and Categorize Application Dossiers
After the fixed defined advertisement period of 28 days (4 weeks) came to an end, both, the HR and the line manager receive a task to review and categorize all dossiers. The categorization is built on three groups: Group A = suitable, group B = maybe suitable and group C = non-suitable. This task is still manual and needs often a collaboration between the involved people. Thanks to the integrated pre-checks, the number of non-suitable dossiers is markably lower.
> The dossier check and categorization is a manual task in collaboration between the HR- and the line manager. This ensures that the best suitable applicants in terms of culture, education, and experience get ranked in group A. The job ad duration is a fixed term of 28 days (4 weeks). This ensures a unified approach for all advertisements. If not enough suitable dossiers are submitted during this time period, the job advertisement process should start from scratch again, not only by posting the job ad in the same version for another period.

## Deactivate Job Advertisement & Google Forms
As soon the HR- and the line manager have confirmed the process step of review and categorization, the HR manager receives the task to deactivate the job advertisements. Once the job ads are taken down from all platforms, the individual google form "Wage request" of that specific job ad is automatically deactivated and the status of the job ad in the list "PublishedJobsInformation" is adapted to closed. This is handled as a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/d7453d37-d4a3-40e8-9fb7-2a0cad089ec1)


# Process 2: Salary Request to Application ID
![2 0_Salary_Request_to_Applcation_ID](https://github.com/DigiBP/Team-Peaches/assets/105595416/3a804b93-eb19-4913-a844-c32af107dcf9)

## Trigger for process 2
Each job advertisement has a direct link to the salary request form. Each time such a form is sent, the process is triggered. Handled by a Make scenario, the system generates a new line within the google spreadsheet that collects all wage requests.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/1c7f4526-4a97-4d92-9450-9008699713e5)
 

## Business rule task: Check if diploma criteria are fulfilled
This business rule task aims to verify if a potential job candidate meets the minimum diploma requirement for the position they are interested in. Each job has an assigned wage grade, ranging from 1 to 38, with higher wage grades requiring more advanced diplomas. By using a decision table (DRD 1.0 Diploma Criteria Fulfilled), the task matches the wage grade of the advertised job with the diploma information provided by the candidate on their salary request form. Its purpose is to promptly reject candidates who do not meet the minimum diploma requirements and avoid inaccurate salary estimates due to ineligible candidates.
![DRD_1 0_Diploma_Criteria](https://github.com/DigiBP/Team-Peaches/assets/105595416/6e3580df-0e6b-4d3e-b4d0-416dbedea172)


After completing the task, the variable "diplomacriterafulfilled" is assigned a value of either true or false. This variable is utilized by the subsequent exclusive gateway to determine whether to proceed with salary estimation or reject the candidate altogether.
If the candidate is not suitable for the open position, he or she gets automatically an answer by the system. This is managed by Make:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/76b0c760-e880-4ef8-8c6e-4575e38b6901)

## Business rule task: Get Maximum Salary
The objective of this business rule task is to determine the maximum yearly salary for the job of interest, based on the assigned wage grade. To accomplish this, the task employs a decision table (DRD 2.1 Get Salary) that references an internal company list to determine the maximum salary for the relevant wage grade.
Once the task is complete, the integer variable "max_salary" is assigned the appropriate value. This variable is then utilized by the subsequent task, "Calculate Approximate Salary," to estimate the salary and can be used to inform the potential applicant about the future maximum.
![DRD_2 1_Get_Salary](https://github.com/DigiBP/Team-Peaches/assets/105595416/f7730ba9-61a8-46b9-ab9f-e08f72ce4767)


## Business rule task: Get Deduction Factor
The objective of this business rule task is to determine the deduction factor that will reduce the maximum salary based on the potential applicant's age, experience, and diploma. The task employs a Decision Requirements Diagram (DRD 2.2 Deduction Factor in Percentage) consisting of four decision tables to compute the percentage by which the maximum salary will be lowered for salary estimation. These decision tables embody the HR department's approach for calculating the salaries of new employees, which serves as the foundation for salary negotiations during interviews and is based on experience.
The first three decision tables compute the percentage deduction for young workers, those with less experience, and those with lower diplomas. The input data include the age, professional experience, diploma information provided by the potential applicant, as well as the wage grade of the advertised job. The results of these decision tables are then fed into the final decision table, which aggregates the deductions and returns the value of the "deduction_factor" variable as a double data type. This variable is then utilized by the subsequent task, "Calculate Approximate Salary," to estimate the salary.
![DRD_2 2_Deduction_factor_age_factor](https://github.com/DigiBP/Team-Peaches/assets/105595416/d04e32a6-8fdb-40a7-972c-29422fc6f826)
![DRD_2 2_Deduction_factor_diploma_factor](https://github.com/DigiBP/Team-Peaches/assets/105595416/251ee1da-01c2-4f82-b665-e5fc7b2ca390)
![DRD_2 2_Deduction_factor_experience_factor](https://github.com/DigiBP/Team-Peaches/assets/105595416/afd4920b-5db4-4fe2-a2ec-2f4e044d1ca7)
![DRD_2 2_Deduction_factor](https://github.com/DigiBP/Team-Peaches/assets/105595416/15aea25c-c8bf-4bbf-835e-0c949c4d3943)


## Business rule task: Get Child and Educational Allowances
The goal of this business rule task is to determine the rates for eventual child and educational allowances that depend on the cantonal regulations of the job’s office location. It's worth noting that the company has three different locations, each with distinct cantonal rates. (Side note: For simplicity, only child allowances for children under 16 years and educational allowances for children between 16 and 25 years are considered, and it is assumed that the applying candidate will receive these allowances.)
To obtain the relevant rates, a decision table is utilized that takes the office location of the advertised job as input data. The rates are then recorded in the integer variables "child_allowances" and "educational_allowances," and stored in the "allowances" result variable as a list. As a result, the implementation's "Map decision result" is of type singleResult, rather than singleEntry, which is used in other business rule tasks.
![DRD_2 3_Child_Allowances](https://github.com/DigiBP/Team-Peaches/assets/105595416/dcbc4a6a-08f8-41d3-8b31-2bbe462c5507)


## Calculate approximate salary
The objective of this business rule task is to estimate the salary for the potential applicant based on the data obtained from previous business rule tasks. To perform this calculation, the task employs an expression that subtracts the percentage calculated in the "Get Deduction Factor" task from the maximum salary. Following this step, the task multiplies the child and educational allowances by 12 and adds the result to the previous calculation to arrive at an estimated yearly salary.

Expression: _#{max_salary * (100 + deduction_factor) / 100 + 12 *child_allowances + 12 * educational_allowances}_

## Send Salary, Application ID and Link to Applicant
The system sends automatically an e-mail to the respective candidate with the estimated approximate salary, the application ID as a security key and the direct link to the form "Upload Application". Beside that, the applicant receives a summary of all data that were submitted within the salary request. This is handled by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/637b69ed-9813-4c33-a393-69cfa313de6e)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/4c9789e5-8d79-4a89-a338-32ccf5e57e7a)
 
## Save estimated Salary and Application ID
As soon the applicant is informed about the results of the pre-check, the system saves these results for each wage request. This is handled by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/38c1b783-5c4d-4e41-a544-2425aefaeb05)
> The more information about an applicant, the better. With this step, it is ensured that the hiring team exactly knows what results an applicant received and which pre-ckecks were done. That enables the team on the one hand, that they can provide a consistent offer once it comes to the end of a hiring process, on the other hand they have the possibility to deny applicants that would be in a wage range that is not covered by this position.

# Process 3: Job Application to Storage
![3 0_Job_Application_to_Storage](https://github.com/DigiBP/Team-Peaches/assets/105595416/c2b4d411-3e6f-48d0-87fb-156c83c81df5)

## Trigger for Process 3
Each candidate who successfully closed the pre-check receives an e-mail with a direct link to the form "Upload Application" and the needed application ID as a security key. Each time a candidate uploads an application with a CV and a short character listing (5 adjectives, comma-separated), the process is started by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/013f8013-6a65-478e-aa9d-727f5e563063)

## Save Data and Files in Data Base
All uploaded data are automatically saved on google drive by the system, this is handled by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/4941b258-fa07-42f1-ad1d-9bfaa151e58b)

For each applicant, the system generates a new folder within the respective job folder and saves the CV:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/116d4920-4118-41ca-9c24-54a475c4dd03)

Additionally, all further data like motivation description and a direct link to the CV are saved within the list of all applicants for that specific job position:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/8facace0-a9be-4359-ac66-123b606e3da3)

## Error handling: Application ID not valid & send Mail invalid Application ID
The hiring company wants to know which salary request instance belongs to which application dossier. Therefore, each possible candidate receives an application ID after a successfull completion of a salary request. This ID is needed to submit an application dossier. If an applicant submits an application with an inexisting ID, the applicant receives an error message with an e-mail. This interupting event and the followed action is managed by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/0218be9e-4745-4562-b88c-026bcd16507c)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/a657e833-25f9-4333-b017-44d5aee7df44)


## Confirm Reception of Dossier
Once the storage of an uploaded application was successful, the respective applicant receives an automated confirmation E-Mail, this is handled by a Make scenario:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/6d585c4e-50e7-48c5-97d2-91aa9494ec98)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/8ba23698-023d-4e1a-b958-6cda601b18ac)

## AI: Compare CV with Job Description
The war for talents is reality. Nevertheless, a company receives often a lot of applications for a single job ad. An automated comparison of the job description with the submitted CV by using OpenAI is a valuable help for the HR manager. The prompt is written for an HR manager finding out if a CV matches the job requirements, the result is printed in one cell in the google drive sheet, explaining which requirements are matched and which not.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/fedf79f2-3abc-4e07-a833-9647c6c2b835)
The process is managed by Make:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/198f8fb9-5dfd-446f-82da-11798c090705)
> Using OpenAI for comparison is on the one hand a time saving step for the hiring company, on the other hand it gives the HR manager the possibility to have an unbiased evaluation based on written facts.

## AI: Generate and store AI picture of Motivation Description
In parallel to the AI supported CV and job ad comparison, the process writes automatically a suitable prompt by using OpenAI and generates afterwards an artificial picture by using EdenAI. The process is handled by a MAKE scenario and stores the URL link directly in applications list where all other information are collected.
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/369c2741-68bb-4ec7-a9cc-3978f0061a83)
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/560baebc-9467-499d-8639-f4e47f10b674)

The picture can be opened by clicking on the URL link. As the prompt and also the picture generator are using AI, the result is always different as well if a motivation description would be identical. A picture could look like this:
![image](https://github.com/DigiBP/Team-Peaches/assets/105595416/e340a744-d165-436a-915e-56e8ec9317b3)

> The artificial picture generated by a combination of OpenAI and EdenAI provides the HR manager with a very good starting point for the first interview. Beside the fact that it enables a relieved smalltalk, the hiring company can observe how the applicant reacts to AI generated content. That enables a certain conclusion regarding openness, creativeness and digital thinking.

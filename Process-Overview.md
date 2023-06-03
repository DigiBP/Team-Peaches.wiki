# AS IS
The AS IS process is described and modelled as a strategic process model according to Freund & Rücker (Freund & Rücker, 2019). This enables the involved stakeholders a basic understanding of the current situation on a high level.

## Stakeholder
| **Role** | **Description** |
| :--- | :--- |
| Applicant  | People who read the job advertisement and submit their application dossier in order to get an invitation for a first interview.  |
| HR Manager  | The person that is responsible for the hiring process. He or she advices the line manager regarding candidate-position-fit and ensures that all HR regulations of the company and also the law are fulfilled.|
| Line Manager  | The responsible manager who has a vacancy in his team or department, this person will take the last decision in the hiring process. The selected candidate will report directly to this manager as soon as he or she has started the new job.|

## Process: Compile Shortlist of Applicants
![AS_IS_Compile_Shortlist_of_Applicants](https://github.com/DigiBP/Team-Peaches/assets/105595416/74674da6-4b00-4412-948e-8d0ced49cbdf)
The starting point for the process in scope is an approved staff application and ends with the first shortlist of applicants who all fulfill the must-criteria. An HR manager has a finalized job advertisement for an open position and posts this on one or several online job platforms. All interested people are reading it, potential candidates prepare and submit their application dossier according to the available information from the job advertisement. The HR manager receives all submitted dossiers and creates a file for each applicant, before confirming the entrance of the application to each applicant. After a certain time, the responsible HR manager checks the dossiers of all applications received and ranks the dossiers in different groups. The responsible line manager does the same afterwards. Once the two rankings are adjusted and aligned, the shortlist of applicants is ready to be proceeded in the upcoming process. When not enough suitable applicants are available, the job advertisement is reposted by the HR manager again, maybe on other job portals additionally.

## Pains
Beside missing digitalization and automation, not all relevant information are transparent before a candidate prepares and submits a dossier. That leads to the situation that the HR and line manager spend time on dossiers they wouldn’t have received otherwise. In addition, the candidates who submitted their dossiers without fulfilling the must-criteria’s or without knowing the relevant salary range, spent time and effort for the waste as well. Their motivation and attitude towards the company decreases quite fast, if they later in the process realize that their application was for the waste already at the beginning. These circumstances reduce efficiency and damages the reputation of a company and also its employer branding.

# Digitalization and Optimization Potential
The AS IS process is a manual process without digital links. The process offers by digitalization and innovation two main approaches for improvements. On the one hand, modeled tasks can be standardized, digitalized, (partially) automated and integrated. On the other hand, transparency and effectiveness can be increased by automating and integrating the check of job-applicant-fit as an innovation. These steps are not modeled in the AS IS process, because this information check and exchange does currently not happen before an applicant decides to prepare and submit a dossier. In this step, prospective candidates for an advertised job receive information with just a few clicks as to whether the minimum education requirements are met and approximately how high the expected salary would be. Furthermore, a company can improve its mid- and long term reputation and employer branding. In todays war for talents, a company has to excite new applicants by using uncommon methods and inputs. This can be reached by implementing AI innovations. At least today, that still sets a company apart from its competition. 

# TO BE
In order to keep the process lean and to reach a stable process flow, the project team decided to split the former AS IS process into three single processes. This approach ensures that the single processes can be used as a trigger for other ones and that each job ad, each salary request and each job application can be processed as a single process instance.

## Stakeholder
| **Role** | **Description** |
| :--- | :--- |
| Applicant  | Potential candidates who read the job advertisement and are interested in the position and maybe submit their application dossier in order to get an invitation for a first interview.  |
| HR Manager  | The person that is responsible for the hiring process. He or she advices the line manager regarding candidate-position-fit and ensures that all HR regulations of the company and also the law are fulfilled.|
| Line Manager  | The responsible manager who has a vacancy in his team or department, this person will take the last decision in the hiring process. The selected candidate will report directly to this manager as soon as he or she has started the new job.|

## Process 1: Job Advertisement to Shortlist
![1 0_Job_Advertisement_to_Shortlist](https://github.com/DigiBP/Team-Peaches/assets/105595416/b7183de7-d1a2-4b97-a487-467e74d023c7)
An HR manager received an internally approved staff application for an open position. He or she checks and specifies needed meta data like wage grade, job title and description and office location in the HR-System (simulated by Camunda). The system creates a specific business key for that open position and a related data folder on Google drive. In the next step, the workflow generates a specific wage request forms for that open position and stores that on Google drive before inserting the new open position also in the overall job information spreadsheet on Google. Afterwards, the HR manager checks and specifies the forms before posting the job advertisement on one or several online job platforms. The advertisement contains the direct link to the wage grade request forms, which is generally handled in process 2 (Salary Request to Security Key). 
As soon the duration of the job advertisement is expired, the HR manager receives a task in Camunda to deactivate the job ad and the specific forms that was created for this position. The HR manager reviews and ranks all received dossiers before the responsible line manager is doing the same. Once all dossiers are reviewed and ranked, the shortlist is ready to be proceeded in the next process that is out of scope in that project. The job ad duration is a fixed term of 28 days (4 weeks). This ensures a unified approach for all advertisements. If not enough suitable dossiers are submitted during this time period, the job advertisement process should start from scratch, not only by posting the job ad in the same version for another period.

## Process 2: Salary Request to Application ID
![2 0_Salary_Request_to_Applcation_ID](https://github.com/DigiBP/Team-Peaches/assets/105595416/f924510b-2959-45e6-9d8b-c67b57912d91)
Potential candidates can check their “candidate-position-fit” with the possible salary range for the open position. The process starts with a digital form that is completed by the candidate. This form collects information like age, education, experience, main skills and if the candidate has children below 16 years or not. All information is collected in a structured way by pre-defined cells. The process checks if the diploma criteria are fulfilled; if not, the candidate receives the appropriate information, and the process is already finished. If the diploma criteria are fulfilled, the process checks in parallel the maximum salary, the corresponding deduction factor, and the possible child/ educational allowances the potential candidate would get. All these factors are needed to calculate the approximate salary and the maximum salary that the specific potential candidate would get. The system informs the candidate in a message and provides him or her with a corresponding security key and with a link for a dossier submission. With this feedback, the potential candidate is either fully motivated to prepare and apply for the position (Process 3), or the potential candidate is not anymore interested in the open position and doesn’t invest time for an application process without positive outcomes. 

## Process 3: Job Application to Storage
![3 0_Job_Application_to_Storage](https://github.com/DigiBP/Team-Peaches/assets/105595416/4a79acfa-3f3b-47ba-b261-67163720254c)
If a potential candidate decides to apply officially for the position, the whole application dossier has to be prepared and submitted. After receiving this dossier, the system saves the candidate dossier accordingly in a new drive folder and sends a confirmation to the applicant. If the applicant used a wrong application ID, he or she gets an error message, the application dossier is not stored in that case. Otherwise, the submitted CV is automatically compared with the applicable job ad by using OpenAI, the result is stored on google drive. Furthermore, by implementing EdenAI the process generates an AI picture of the motivation description of an applicant and stores the URL of the picture on google drive as well.

## Gains
Thanks to the digitalized processes and integrated innovations, the first shortlist includes already only candidates who are aware of their “candidate-position-fit” and the applicable salary range. Both the candidates and the hiring company do not waste time and effort for unmatching applications. Furthermore, the applicants can get excited of the implemented AI innovations, what also improves the company reputation over mid- and longterm views.

# Feature Backlog
The subsequent listed features are ideas for further sprints in order to enhance the application process and to gain even more efficiency and effectiveness for all involved parties.

* Automated applicant information regarding the outcome of dossier reviews
* Enhance applicant-position-fit with must-criteria’s regarding further skills, education, and experience -> creating a profile how big the overlap is.
* Automated posting and monitoring of job ads on social media platforms
* Automated calculation of commuter time from the current home to the possible new working place (SBB API integration)
* Booking of responsible HR Manager according to his/ her outlook calendar (Microsoft Outlook API integration)
* Activity feed with incoming dossiers for digital HR office wallboard -> Motivation
* Possibility to withdraw an already submitted dossier (if someone got another job or is not interested anymore)
* Extract anonymised data of applicants and process performance -> Train AI model and derive optimizations based on data
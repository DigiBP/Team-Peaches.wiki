In this chapter, the developed features regarding digitalization, automation, and innovation are described.
> Justifications are always written as a blockquote!

# Digitalization and Automation

## Trigger for process 1
The first process is started using Postman. The message contains a draft job advertisement from a previous process that is out of scope in this project. The incoming message from the previous process is simulated with postman. It is a POST command to _https://digibp.herokuapp.com/engine-rest/message_. Body type raw with JSON, the needed code is stored in this code repository.
> Postman is the most easiest way to simulate the prior process that triggers the process in scope of this project.

## Check and specify job information
This task is semi-automated. As soon the job advertisement is checked and meta data are specified in Camunda, the data are stored in the HR system.
> The project team decided to use a semi-automated task because it allows the responsible HR manager to check the content of a specific job advertisement and defining relevant meta data accordingly (needed diploma, applicable wage grade, office location, job title, and job description).

## Create business key for job advertisement
All incoming wage requests and application dossiers need to be mapped to a specific job advertisement. The specific Java Inline Script in Camunda generates a random number as business key for each job advertisement.
`execution.setVariable("instance_id", Math.floor(Math.random() * 901) + 100);`
> Allows a clear structure and overview over a long time period. 

## Create folder for job advertisement
This step is managed with Make. a webhook is connected as execution listener to the Camunda workflow engine. As soon a new business key is created, the Make scenario generates using HTTP request a new folder for that particular job advertisement on Google drive.
![image](https://user-images.githubusercontent.com/105595416/235839486-a9137f88-bf3f-444f-9e89-ff93aa5955fd.png)

> The automated generation of folders ensures that the folder structure stays consistent in naming and definition.

## Create forms for job ad and store in Google drive
This automation is managed by Make. A webhook ist connected as listener regarding newly created job folders. As soon that happens, a specific google forms for the wage request process is generated and stored in Google drive.
![image](https://user-images.githubusercontent.com/105595416/235839904-1445f41a-523a-44e1-8f01-9229f607ca54.png)
> The automated way generating the main parts of the wage grade request forms ensures beside time efficiency that all relevant fields are inserted and that the structure is consistent.

## Insert job information in job overview/ history

## Post job advertisement 
google doc with link to dynamic google form

## Ask line manager to review application dossiers

## Send rejection to not suitable applicants

## Invite desirable applicants

## Extract statistical data about published job advertisement

## Delete data of rejected applicants

## Trigger for process 2

## Check if diploma criteria are fulfilled

## Get maximum salary

## Get deduction factor

## get child and educational allowances

## Calculate approximate salary

## Send salary and link to applicant
Send Approximate Salary, Maximum Salary and link to application form

## Confirm reception of dossier

## Save applicants data and files in data base


# Innovation

## Applicant-Position-Fit
Automated salary request possible

## xy

# Error Handling

## Feature xy
y

# Feature Backlog
The subsequent listed features are ideas for further sprints in order to enhance the application process and to gain even more efficiency and effectiveness for all involved parties.

* Candidate-position-fit with must-criteria’s regarding skill, education, and experience -> creating a profile how big the overlapping is.
* Automated posting and monitoring of job ads on social media platforms
* Automated calculation of commuter time from the current home to the possible new working place (SBB API integration)
* Booking of responsible HR manager according to his/ her outlook calendar (Microsoft Outlook API integration)
* Activity feed with incoming dossiers for digital HR office wallboard (e.g., with Jira) -> Motivation
* Withdrawal of already submitted dossiers (if someone got another job or is not interested anymore)
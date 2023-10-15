# Software Requirements Specifications guide
## 1.0 Introduction
### Product Description:
* The ie-bank-infra repo is one of the three repos constituting the IE-bank project for the Software Developments and DevOps course. The objetive of this project was to apply the learnings throughout the course. Theoretically, the business analysts from "your organization" have asked the IT director to develop new features and deploy the web application into an User Acceptance Testing environment (UAT) so that they can test the application before releasing it to production. In addition, the application had long overdue technical debt, and a correct GitHub workflow strategy had to be implemented to allow for CI/CD. 
* This improved version of the initial bank system includes an improved frontend, with an added feature "countries" to each bank account created, deployment to two environments, and increased testing of the code. 

## 2.0 Assumptions, Constraints, Schedule and Design
### 2.1 Assumptions
Assumptions are statements about future situations, beyond the control of the project,
whose outcome influence the success of a project. Identify basic assumptions upon which
the specific software requirements depend such that if the assumptions change, the
requirements also change. Assumptions include:
* The bank system is based on the assumption that the resources are going to be deployed on Azure. 
* The Front End works on Vue.js and the backend works on Flask. 
* All three repos are working on the assumption that there is an intention to automatically deploy changes, thus the workflow that automatically deploys the changes to Azure. If that were not the case, then the workflow strategy has to be changed. 
* The backend is working with a PostgreSQL database.

### 2.2 Constraints
Constraints are conditions outside the control of the project that limit the design
alternatives. Describe any high level items that limit the developer's options for designing
the software such as: 
As the project was part of an assignment for the Software Development and DevOps course, it was constrained to: 
* Frontend programming language: Vue.js
* Backend programming language: Python Flask app
* Cloud environment: Azure

### Milestones and Deliverables: 
* Project had a deadline set for October 15th, 2023.

## 3.0 General System Description
### 3.1 System Context
* The functionalities of the IE bank app are self contained as they do not rely on any externalities other than the ones contained inside the three repos that constitute it. However the system is deployed on Azure and therefore depends on the working of Azure. 
* The system is composed of three repos that work together to deploy the functionalities: 
> IE-Bank-Infra: Contains the blueprints for cloud deployment. 
> IE-Bank-fe: Contains the front-end application code. 
> IE-Bank-be: Contains the back-end application code, unit and functional tests, API routes, and data models. 

### 3.2 System Environments and Modes
Describe the environments the proposed system requires; such as: test, development,
production, etc. Modes could consist of recovery, standby, outage, debug, etc.
The system is programmed with three environments in mind: 
* Local: intended for local development and testing. 
* Development: For 
* User Acceptance Testing: 

### 3.3 User Characteristics
Describe those characteristics of the end users that have an effect on the specific
requirements of the software. Some items to consider include:
* Input display and user interface/User Operations and Practices: The user interacts with the system through the frontend. It allows the user to create, edit and delete accounts. The frontend is designed to be easy and intuitive. 
* Operator control requirements

### 3.4 Operational Scenarios: 
4.4 Operational Scenarios
* Normal Operation: Customers manage accounts, perform transactions, and access support through the user-friendly interface. Works as it designed to do so. 
* Maintenance Mode: Temporarily limits customer possibility to access, edit or add accounts, displaying a maintenance message. Regardless, the backend operations continue, ensuring system updates and data integrity.
* Disaster Recovery: The system quickly switches to backup servers or cloud instances in the event of server failures or outages. 

###3.5 Standards, Procedures, and Processes Used in this Project:
* Documentation Procedures: Each repo contains a ReadME file, with the instructions to run the software locally for further development. In addition, this Wiki page provides a full detail of the process. 
* Software coding standards: The project implements best practices in software development. The coding style style commits to making the code as readable as possible, by respecting naming conventions, code structure, and documentation within the source code. The objective of maintaining a good coding standard is to allow for development collaboration. 
* Branching strategy: The code encompasses a branching thesis where the UAT environment is the only environment deployed from the main branch, while other branches deploy the development environment. The workflows ensure that development is only deployed it pushes are made from alternative branches. This guarantees that users don't have access to any unfinished features. 

## 4.0 Functional Requirements
These requirements should describe high-level business functions performed by the
system. Each requirement should be uniquely numbered and identified for traceability.
* Business requirements: The system aims to meet the main business requirement that is being able to access, create and manage accounts. Therefore the system is built to allow these functionalities.
* Sources of inputs: Data is inputted by the user in the form of account information. The data accesses the software through the frontend, and is received by the backend to be stored into a PostgreSQL database. Data fields admitted are: user name, user country, and user currency. The system creates other values such as the ID number.  
* Describe the range of validity of input and validation: different types of input validity applies for different types of data. For example, currency currently admits either euros or dollars, ID number has to be a unique value, to say a few. 
* Error Handling: The system checks the input data is valid, and in the case its not, does not allow for the creation/editing of an account. 
* Describe the outputs required: The system output consists of data retrieved from the database through API routes, which is used to display existing accounts visually. To create/edit an account, the output is manifested as a "Account successfully created banner".
* Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM)
helps track the requirements and features of the software throughout the software
process.

| Requirement description | Code developed repo  |
| -------- | -------- |
| FE - Creating homepage | [Homepage](https://github.com/gretalerer/ie-bank-fe/blob/main/src/components/homepage.vue) |
| FE - User input country |[User input country](https://github.com/gretalerer/ie-bank-fe/blob/main/src/components/AppAccounts.vue) | 
| BE - API modification to allow country |[Country API](https://github.com/gretalerer/ie-bank-be/blob/main/iebank_api/routes.py)|
| BE - Increase testing (done both for functional and unit tests) | [Tests folder] https://github.com/gretalerer/ie-bank-be/tree/main/tests |
| INFRA - Implementing an automatic Azure deploy strategy | [Infra workflow](https://github.com/gretalerer/ie-bank-infra/blob/main/.github/workflows/ie-bank-infra.yml) |


## 6.0 Interface Requirements
• Specify major interfaces between system and users.
• Specify descriptions of each interface, if any, between the application system and
external hardware devices as well as interfaces to other application systems
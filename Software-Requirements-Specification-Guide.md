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
* Local: intended for local development and testing. Developers use this environment on their local machines to write, debug, and test code changes.
* Development: Dedicated environment for collaborative software development and integration. Its a centralized repository where developers merge their code changes for integration testing.
* User Acceptance Testing: Environment for user acceptance testing before the software is deployed to production. Provides a platform for end-users to validate and approve the software's functionality.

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

### 3.5 Standards, Procedures, and Processes Used in this Project:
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
| BE - Increase testing (done both for functional and unit tests) |[Tests folder](https://github.com/gretalerer/ie-bank-be/tree/main/tests)|
| INFRA - Implementing an automatic Azure deploy strategy | [Infra workflow](https://github.com/gretalerer/ie-bank-infra/blob/main/.github/workflows/ie-bank-infra.yml) |


## 5.0 Interface Requirements
* Specify major interfaces between system and users.
* The main interface between the system and the users is the frontend application. The frontend works as the entry way into the system, in addition to it being the main way of doing data manipulations. It could be seen as the gateway of the system.
* In order to interface with the cloud, the Azure portal is used. Although as the whole cloud infrastructure is automized, the user shouldn't be meddling with the portal. 
* The backend is the interface between the system and the hardware devices.

## 6.0 Data Management
### Primary data sources: 
The primary data source for the system comes from user inputs in the shape of bank accounts. The data is stored in a PostgreSQL database. 
### Data representation: 
Each account (data unit) is managed as a object with methods: name, country, account_number, currency, balance, and status. At the moment, the only modifiable value is "Name", with an intention of making all others editable. 
ata Retention, Archival, and Warehousing:
### Data Retention: The system retains account data for active accounts as long as they remain in use. Inactive or closed accounts might be retained for a specified period for auditing and record-keeping purposes, as per legal and regulatory requirements.

## 7.0 Non-Functional / Operational Requirements
Describe the non-functional requirements; do not state how these requirements will be
satisfied.
### 7.1 Security, Availability, Reliability, Recoverability and Business Continuity
Describe the attributes of each of the topics listed
* Security: There will be a logging in system to ensure access only to the right users. The security systems will probably have two-factor authentication, or any other state of the art user authentication. 
* Availability and Reliability: Azure's SLA agreements ensure proper functioning of the app. The system should be available 24/7 with scheduled downtime programmed and noticed to users. 
* Recoverability: The database will be copied into another database to ensure that the data is recoverable. In addition, periodical ETL operations will be done and data will be copied into a data warehouse. 
* Business Continuity: From a business perspective, the business team ensures that in the case of failure, the users data is protected, the funds are still reachable and can be returned to the user, and in the case of system collapse, system resumption as soon as possible.
### 7.2 Maintenance and Support
* The main concern of the Bank System from a business perspective is the fact that the system is dealing with people's money. Thus, there will be a strong customer service implementation in order to ensure communication with the user. 
* In addition, the software will always be under inspection with tools such as Azure App Insights to ensure that faults are treated before its too late.

### 7.3 Performance, Capacity and Scalability
* System aims to be able to process all its demands at a given time. Therefore it is deployed taking into account Online Transaction Processing (OLTP) standards to meet high availability and low latency requirements. The database implemented fits this framework as it is not thought for calculations but for easy access and retrieval.  
* Taking into account this is a bank within a high-income university with around 8000 students, the bank estimates around 3000 simultaneous users per unit time. This would mean around 2000 transactions per unit time. 
* Bank system is expected to grow at a rate of 40% per year, slowly penetrating the whole IE market.

### 7.4 Technical Reviews, Audits, and Walk-Through
Describe the schedule for review meetings, the description of the reviews, and the
pass/fail criteria.
* Schedule for Review Meetings: The system will undergo regular review meetings conducted quarterly, focusing on different aspects of the system's performance, security, and reliability.
* Performance Review: This review assesses the system's response time, processing capacity, and efficiency, ensuring it meets the demands of concurrent users and transactions. In addition it will review reliability, accessibility and the need for scaling. 
* Security Audit: Security protocols, including user authentication, data encryption, and access control mechanisms, will be audited to identify vulnerabilities or potential risks. Regular testing to ensure the system can't be penetrated will also be ensured.

## 8.0 Software Modeling
### 8.1 Use Case and Sequential model
Use case: creating an account: 
1. When a person declares their intention to open a new bank account, the procedure starts.
2. The user is prompted by the system to submit their data: name, country, and currency. User inputs its data.
3. The system creates a new bank account, assigns a distinct account number and initializes it. 
4. The system displays the allocated account number to the user and informs them that their account creation was successful.

Alternate flows: 
5. If the data was wrongly inputted, the user decided to modify the data. 
Postconditions: The user can now obtain data and perform functions according to his registered access level.

### 8.2: Class model: 
The data structure that holds the accounts as explained before, is a class object. 

## 9.0 Software Quality Assurance: 
### 9.1 Testing plan:
* The primary objective of the testing methodology is to verify the software's resilience and dependability by covering every facet of the system, including user interfaces, APIs, and database capabilities, using both functional and unit testing approaches.
Unit tests will be made to ensure proper individual functioning of parts, while functional tests will ensure the correct functioning of routes, APIs and connections. 
* Apart from the tests initially conducted, two unit tests and two functional tests were added to the system to ensure further testing and delivery. 
* Unit Testing:
> Account Balance Update Test:
Objective: Verify the correct update of an account's balance after deposit operation. 
Procedure: Using a predefined test case where the initial balance is the predefined balance (0.0). Check if the balance is updated correctly.
 
> Account Status Change Test:
Objective: Validate if the account status changes appropriately.
Procedure: Use predefined test cases where the account status transitions from 'Active' to 'Inactive'. Check if the status is updated correctly.

* Integration Testing:
> Get Single Account Test:
Objective: Ensure the '/accounts/<account_id>' endpoint returns valid responses for a given account ID.
Procedure: Use a Flask testing client to make a GET request to a specific account endpoint. Check if the response status code is 200.

> Update Account Test:
Objective: Confirm the '/accounts/<account_id>' endpoint updates data correctly for a given account ID.
Procedure: Use a Flask testing client to make a PUT request with updated data to a specific account endpoint. Check if the response status code is 200.

### 9.2 Documentation Plan:
Documentation is aimed both for the user and the developer, in order to allow easy navigation through the system, as well as collaborative development. 
* User Manual: Detailed guide for end-users, explaining how to navigate the application, perform common tasks, and troubleshoot issues.
* Administrator's Guide: Comprehensive documentation for system administrators, covering installation procedures, configuration options, and maintenance tasks.
* Developer's Guide: Technical documentation aimed at developers, providing insights into the application architecture, APIs, and codebase organization.

## 10 Delivery, Installation and Acceptance: 
* Installation: The software is not installed but accessed through the FE page, which is an Azure app. Developers can install the software to continue developing by following the ReadME file located in GitHub. 
* Usability: The user interface is designed following UX best practices, ensuring intuitive navigation and user-friendly interactions.
* Acceptance: The software will be considered accepted when it successfully passes predefined test scenarios, demonstrating adherence to functional requirements and user expectations. Stakeholders and end-users will provide feedback during a user acceptance testing (UAT) phase, after which any necessary adjustments will be made before final deployment.

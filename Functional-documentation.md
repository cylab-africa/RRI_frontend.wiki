# RRI Functional Documentation

## Introduction

Responsible Research and Innovation (RRI) is a framework that emphasizes the alignment of scientific and technological innovations with societal needs and values.

The RRI tool is a web platform designed to evaluate the alignment of projects with the RRI framework by incorporating key principles such as transparency, inclusion, gender equity, etc. The tool provides comprehensive reports that guide designers in considering the broader impacts of their innovations on society and the environment.

## Scope

The RRI tool enables users to evaluate their projects against the RRI framework by guiding them through a series of structured questions.

Upon completion, users receive a report and a score that categorizes their project into one of three tiers:
- **70% to 100% (Green)**: Strong alignment with RRI principles
- **50% to 69% (Orange)**: Average alignment
- **Below 50% (Red)**: Insufficient alignment with RRI standards

It is important to note that the tool is intended as a self-assessment resource and does not provide definitive proof of a project's compliance with the RRI framework. The accuracy of the evaluation is dependent on the honesty and accuracy of the responses provided by the user.

## Functional Requirements

### Features
- Website users should be able to create an account on the platform.
- A registered user should be able to start a project evaluation.
- A registered user should be able to display evaluation results from the current evaluation and previous evaluations.
- A registered user can download a report of one of their evaluations.

### Use Cases


#### **1. Registration**
-------------------------------

**Participating Actors**: The use case is initiated by any user browsing the website.

**Brief Description**: This use case allows any website user to create an account on the platform to:
- Evaluate their projects
- Receive evaluation results
- Download evaluation results

**Flow of Events**

**Basic Flow:**
1. The use case starts when a user requests to register an account on the platform.
2. The system displays two choices:
   - A form to fill in their email, username, and password.
   - A button to login with Google.
3. The user chooses an option and fills the form.
4. The user submits the form.
5. The system registers the user and returns a success message.
6. The system should return the user to the home page.

**Alternative Flows**: N/A

**Business Rules**: N/A

#### **2. Start Project Evaluation**
---------------------------------------------------------------------------------

**Participating Actors**: The use case is initiated by registered users (temporary or permanent accounts).

**Brief Description**: This use case allows users to evaluate their projects and receive results and a report.

**Assumption**: Users should be logged in with a permanent or temporary account.

**Flow of Events**

**Basic Flow:**
1. The use case starts when a user requests to start an evaluation.
2. The system displays a form to select or register a new project name.
3. The user fills the form and submits it.
4. The system registers/selects the project and redirects the user to the evaluation form.
5. The user responds to questions in the evaluation form and submits it.
6. The system registers the submitted answers and redirects the user to their dashboard for results.

**Alternative Flows**: N/A

**Business Rules**:
- Project name should be at least 3 characters.
- The user should know how many questions remain to answer in the evaluation.
- The system should not allow users to skip questions.
- The system should allow users to select N/A if they do not want to respond to some questions.

#### **3. Display Evaluation Results**
--------------------------------------------------------

**Participating Actors**: The use case is initiated by registered users (temporary or permanent accounts).

**Brief Description**: This use case allows users to see results of their current or previous evaluations.

**Assumption**: Users should be logged in with a permanent or temporary account.

**Flow of Events**

**Basic Flow:**
1. The use case starts when a user requests to see evaluation results.
2. The system displays the recent evaluation results and a list of previous projects.

**Alternative Flows**: 
- **Alt 1 Step 2**: The system may also display a message indicating that the user has not done any evaluation yet.

**Business Rules**: Projects are ordered descending according to the date they were initiated.

#### **4. Download Evaluation Report**
---------------------------------------------------

**Participating Actors**: The use case is initiated by registered users (temporary or permanent accounts).

**Brief Description**: This use case allows users to download reports of their current or previous evaluations.

**Assumption**: Users should be logged in with a permanent or temporary account and should have completed at least one project evaluation.

**Flow of Events**

**Basic Flow:**
1. The use case starts when a user requests to download an evaluation report.
2. The system displays a form to fill in personal information to be displayed on the report.
3. The user fills the form and submits it.
4. The system compiles all the questions and answers of the selected evaluation to form a report and downloads a PDF report.

**Alternative Flows**:
- **Alt 1 Step 2**: The system picks information from the authenticated account session.

**Business Rules**: N/A


## User Interface (UI) Requirements

1. **Home page**: Should describe the RRI framework and explain what the platform is about.
2. **Evaluation page**: This page displays the questions and placeholders for answers.
3. **Results page**: The results page should have a list of all projects evaluated and display results for each selected project.
4. **Report PDF**: The PDF report contains a more detailed evaluation result report and advice.

## Non-Functional Requirements

### Performance

- The system should have a reasonable response time (<1 sec but not >10 sec) per request for non-intensive activity tasks and (1 sec to 1 min) for activities involving file upload and download. Otherwise, a timeout message should be displayed.
- The system should not send an HTTP payload bigger than 10 MB per request. If such a request is required, the system should divide the response into chunks (pagination) to enhance the system response time on low-quality internet network connections.
- The system should limit the number of projects one can create on the platform to 100 to avoid storage misuse.

### Security

- Passwords should be hashed using the SHA-256 algorithm.
- Browser sessions for temporary accounts should last 1 week (7 days) and one day for a permanent account.
- The session key should be the latest version of JWT generated.

## Acceptance Criteria

- Fully functional in normal conditions (Normal conditions refer to normal environmental conditions and exclude events like cyber-attacks or internet shutdowns).
- Deployed and publicly accessible anywhere.
- The platform should have been tested against security risks.
- The platform should have passed the usability test.

## Appendices

1. **Other documents/links**
   - [API Documentation](https://github.com/cylab-africa/RRI_frontend/wiki/API-Documentation)
   - System design
   - Deployment plan
2. **Temporary accounts**: The concept of temporary accounts was introduced to facilitate the registration process on the platform. When a user is required to register when requesting a service on the platform, and they do not have an account, the system can automatically create a temporary account for them. The account is attached to their web browser and lasts only 7 days.

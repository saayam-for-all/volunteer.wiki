November 30th 2026 @4pm PST
**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Sathvik, Sushma, Shraddha, Neel Harip, Pranshu, Shraddha, Laxmi, Sakshi, Arya Monani

**Key discussion points**
* Pranshu: Tested database changes locally and is working on completing Accept/Deny API integration.
* Satvik: Completed language changes and authorization updates; awaiting clarification on country and state code changes.
* Lakshmi: Working on Organization Details and Identity Document Upload; awaiting database changes and volunteer account access for testing.
* Sushma: Working on Issue 20 backend changes and resolving PR merge conflicts.
* Sakshi: Following up with the database team for additional primary and secondary information fields.
* Neel: Completed backend work for BA Issue 51; reviewing BA Issues 39 and 41 for upcoming tasks.
* Shraddha: Testing Zoom functionality and updating outdated code to match the latest database changes.


November 23rd 2026 @4pm PST
**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Likhita Sathvik, Aditi Sahu, Sushma, Shraddha, Neel Harip, Akshaj

**Agenda**
* Review current progress on BA and microservice issues.
* Discuss pending API changes, testing, and integrations.
* Review MVP priorities and task assignments.
* Identify blockers and next steps.

**Key Discussion Points**
* Neel - Implemented requested changes, including overnight slots, and raised a PR. Asked to post the remaining clarification questions in the BA Issue 51 GitHub thread, tagging Rashmi.
* Akshaj - Completed implementation and raised the PR. Database-related testing for the Accept/Deny implementation is still pending. Akshaj agreed to proceed once the database PR is merged.
* Shraddha - Assigned to test the existing Zoom functionality developed by a previous developer.
* Sathvik - Discussed changing the country field to use country codes instead of country names. After changes, merge into the test branch, update Lambda, redeploy the API, and inform Rashmi.
* BA 40 - Documentation has been shared and reviewed. Further updates are pending until the implementation requirements and final BRD are confirmed.


November 19th 2026 @4pm PST
**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Likhita Sathvik, Sakshi Wadaskar, Aditi Sahu, Laxmi Hatte, Sushma, Pranshu Swaroop, Shraddha, Sai Mani

**Key Discussion Points**
* Sakshi – Issue 120: Contacted Srishti from the database team to discuss adding two additional communication preference fields. Needs to coordinate with the database developer to finalize the database changes. 
* Aditi – Issue 66: Reviewed the BRD and test site to understand the requirements. 
* Sathvik – Issue 43: Will create a separate subtask linked to Issue 43 for the additional database and handler changes, create a new branch, and document the work. 
* Sathvik - Issue 40: Remote volunteer category matching is implemented, but category hierarchy is not yet supported. Compare the old BRD, new BRD, and existing code, and document the gaps and additional features.
* Laxmi – BA Issue 47 / Issue 49: Identity Document API for Issue 47 was deployed to the Dev environment, and Lambda deployment was completed. Authenticated end-to-end testing using a real login is pending, followed by frontend integration. Issue 49 deployment is also pending, with a target of the end of the weekend.
* Pranshu – Issue 198: PR was merged, and local testing confirmed that the first volunteer can accept a request while another volunteer receives a conflict response. Further clarification is needed regarding the requester ID, followed by Lambda deployment and integration with the volunteer assignment endpoint.



November 16th 2026 @4pm PST
**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Likhita Sathvik, Sakshi Wadaskar, Aditi Sahu, Laxmi Hatte, Neel Suyog, Akshaj, Sushma

**Agenda**
* Review developer progress and current task status.
* Discuss pending AWS access and database dependencies.
* Review high-priority issues and expected completion timelines.
* Confirm upcoming team scrum attendance.

**Key Discussion Points**
* Neel – BA Issue 51 / Issue 214: Working on both issues. Waiting for clarification from Kalpana on two questions before proceeding and raising a PR.
* Sakshi – Issue 120: Profile preference page implementation is completed and deployed, including Lambda and API. Waiting for database team confirmation on adding two additional fields.
* Aditi: Completed onboarding and is waiting for a new task assignment.
* Laxmi : Code pushed to the test branch and tested. Lambda access received, but API Gateway permissions are still pending. Deployment and configuration remain.
* Akshaj: #31 - Needs to review the existing Lambda, upload the JAR, and test it. #198 - Database implementation is complete. Both developers will finish the remaining changes and complete testing this week. (ETA this week)
* Sathvik - Language field changes and DDL verification are completed. A user ID data-type mismatch has appeared and requires further discussion. Testing is pending due to database dependencies and missing AWS access for SQS/S3. This issue was identified as high priority.
* Sushma: Continuing Lambda learning. A new task is yet to be assigned.

**Decisions**
* Issue 40 (Volunteer Matching) is a high-priority task and should be completed before Thanksgiving.
* Satvik will focus on Issue 40 before continuing further work on Issue 43.
* Developers should complete testing and update their task progress.
* Attendance at the Friday team scrum call is mandatory.


November 12th 2026
Update on tasks

* Gayatri - Completed local setup and received GitHub and AWS access. Ready for new tasks.
* Aditi - Completed local setup and received GitHub and AWS access. Ready for new tasks.
* Sai Mani - BA#33 - AWS permissions pending. Needs to update GitHub and create PR.
* Neel Harip - AWS access received. Preparing to set up and resolve the API deployment issue.(ETA Last week)
* Laxmi Hatte - #47 & #49 - AWS Lambda access received. Implementation awaiting deployment. (ETA Last week)
* Pranshu #198 - Both implementations merged into test branch. Local testing completed successfully. Frontend integration not completed.
* Sakshi #120 - Main implementation completed. Emergency notification and communication preference fields still need database mapping.
* Sathvik #43- Updated plural names. Run DDL scripts, API's working and lambda also created (ETA last week)
* Sathvik #41 - Check for volunteer match code and how many API's in this task


November 9th & 12th 2026 @4pm pst

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Likhita Sathvik, Pranshu Swaroop, Sakshi Wadaskar, Aditi Sahu, Gayatri, Sai Mani, Neel Harip, Laxmi Hatte, Neel Suyog

**Agenda**
* Review progress on ongoing development tasks.
* Discuss pending AWS access, Lambda deployment, and API testing.
* Review blockers and dependencies across teams.
* Assign new tasks and prioritize pending MVP deliverables.
* Track onboarding and developer availability.

**Key Discussion Points**
* Issue 214 – Neel: Local testing completed, but Postman API testing is pending. AWS access requested from Vijay. Asked to verify the API through Postman before proceeding with Lambda deployment.
* Profile Availability API – Neel: Availability API was tested by Rashmi. Further verification and deployment activities are pending. (ETA this week)
* Sai Mani: Working on BA Issue 33. API implementation and local testing completed. AWS permissions are pending before deployment. Clarification of the API scope and documentation was requested.
* Sathvik: Asked to review existing PR, understand the implementation, and perform testing. (ETA this week)
* Issues 74 and 118 – Lakshmi: AWS Lambda access received. Deployment and testing are pending. (ETA this week)
* Accept and Deny APIs – Pranshu: Backend implementation and initial testing completed. Frontend integration is pending. Lead volunteer assignment must be handled through the existing Request Service endpoint.
* Issue 120 – Sakshi: Two additional fields for emergency notifications and communication preferences require database changes. Waiting for confirmation from the DB team.
* Aditi: GitHub and AWS access received; available for new task assignments.
* Gayatri: Local setup and required access completed; available for new tasks.

**Decisions**
* Developers must regularly update their progress and implementation details in GitHub.
* API functionality must be verified locally and through Postman before AWS deployment.
* Backend endpoints and Lambda deployment should be completed before frontend integration.
* Database-related dependencies must be followed up with the DB project manager.
* Current MVP tasks are high priority and should be completed before the upcoming holidays.
* Developers must communicate delays and meet their committed deadlines.


November 2nd 2026 @4PM PST

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Likhita Satvik, Pranshu Swaroop, Sakshi Wadaskar, Aditi Sahu,Shivani Chouksey, Gayatri

**Agenda**
* Review ongoing development tasks and progress.
* Discuss pending code reviews, testing, and deployments.
* Review AWS Lambda and API Gateway integration.
* Discuss onboarding progress and access requirements.
* Assign new tasks and confirm deadlines.

**Key Discussion Points**
* Pranshu – Accept API: Backend implementation and local testing completed for accepted, requested, denied, and pending scenarios. PR review and further integration testing are pending.
* Sakshi – Profile Preferences: Updated the GitHub status. Waiting for Rashmi to confirm the database design for additional preference fields.
* Sathvik – API Gateway creation and end-to-end testing are pending.
* Developers must document AWS endpoints, response details, and API calling instructions for frontend integration.

**Decisions**
* Backend APIs must be tested through AWS Lambda before being considered ready.
* Frontend integration should be coordinated with Rashmi and the frontend team.
* API documentation must be shared with frontend developers for integration.
* AWS access requests should include all required permissions for Lambda and API Gateway.

**Next Steps**
* Pranshu to merge the PR into the test branch, complete thorough testing, coordinate frontend integration, and update GitHub.
* Sakshi to follow up on the database design and deploy the pending fixes to Lambda.
* Sathvik to complete API Gateway configuration and end-to-end testing, then push changes to the test branch.
* Sathvik to review the latest database scripts and prepare API documentation.
* Aditi to obtain the application properties file and complete local setup.
* Gayatri to request the required GitHub and AWS permissions.


October 26th 2026 @4PM PST

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Hari Chandana Kasula, Likhita Satvik, Laxmi Hatte, Pranshu Swaroop, Akshaj, Sakshi Wadaskar, Sai Mani, Sushma Ravichandran, Shraddha Ghawate, Venkata Phanendra, Aditi, Rayyan Maindargi, Neel Suyog Harip

**Agenda**
* Review the progress of ongoing issues.
* Discuss pending development and code reviews.
* Review testing results and deployment status.
* Identify blockers and dependencies.
* Confirm next steps and deadlines.

**Key Discussion Points**
* Issue 198: Akshaj completed coding and needs to push the code. Pranshu will proceed with implementation after the code is available.
* Issue 32: Akshaj was assigned the task of saving skills and incrementing results.
* Issue 33: Sai Mani is assigned to the issue; further progress needs confirmation.
* Issues 47 and 49: Lakshmi is addressing a PR build error for one issue. Coding for Issue 49 is complete, and code review is pending.
* Lambda and Profile APIs: Satvik is investigating Lambda configuration and API errors. Frontend testing setup is also in progress.
* Issue 120: Sakshi is investigating a PUT endpoint issue caused by a database schema/type mismatch. Confirmation from Rashmi is pending.
* Image Upload: Sakshi's fix was deployed and successfully tested by QA.
* BA Issue 65: Chandana is waiting for the test branch to merge into the development branch before integration.
* BA Issue 22: Chandana is waiting for the required API from the Data Engineering team.
* BA Issue 66: Sri Lakshmi reviewed the documentation; implementation is yet to begin.
* Issue 56: Shradha completed regression testing and identified three bugs to document in the Web App repository.

**Decisions**
* Code changes must be pushed and reviewed before dependent work proceeds.
* Identified bugs should be documented with expected results, actual results, and screenshots.
* Pending API and branch dependencies must be followed up with the respective teams.
* QA testing should proceed once the required fixes and builds are ready.

**Next Steps**
* Akshat to push the code for Issue 198, and Pranshu to continue the dependent work.
* Lakshmi to resolve the PR build error and follow up on the pending code review.
* Satvik to continue Lambda and Profile API troubleshooting and target completion by Thursday.
* Sakshi to follow up with Rashmi regarding the Issue 120 schema mismatch.
* Chandana to begin integration after the branch merge and follow up with Data Engineering for the required API.
* Sri Lakshmi to begin implementation of BA Issue 66.
* Shradha to document the three regression bugs for assignment and resolution.


October 21st 2026 @4PM PST

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Hari Chandana Kasula, Likhita Satvik, Shivani Chouksey, Laxmi Hatte

**Agenda**
* Review progress on current issues
* Discuss pending testing and integration
* Review team attendance and task tracking
* Discuss new task assignments and blockers

**Key Discussion Points**
* Chandana is working on Issue 22 – Request Details for Organization Staff. Unit testing is completed, and clarification is needed on location and distance calculation.
* Lakshmi completed Issue 118 – Upload Identity Document and local testing. Frontend integration testing is pending.
* Issues 187, 188, and 189 have been fixed and tested by Vishak.
* New API tasks need to be confirmed and created before assigning developers.
* Low team attendance and inactive volunteers were discussed.
* Team members need to update GitHub issues and submit timesheets regularly.

**Decisions**
* A follow-up meeting will be scheduled for the Volunteers team at 9:00 AM PST.
* Team members should attend meetings and provide regular task updates.
* Pending frontend integration and testing should be completed.
* Inactive volunteers and task progress will be reviewed.
* New API tasks will be created after confirming requirements.

**Next Steps**
* Complete frontend integration testing for Issue 118.
* Clarify the location and distance calculation requirements for Issue 22.
* Follow up on AWS access and complete pending deployment work.
* Coordinate with Jeevan and Rashmi regarding new API tasks.
* Review volunteer attendance, timesheets, and GitHub progress.
* Schedule the follow-up meeting and inform all team members.

October 14th 2026 @4PM PST

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Hari Chandana Kasula, Likhita Satvik, Sakshi Wadaskar, Shivani Chouksey

**Agenda**
* Review progress on current issues
* Discuss testing and deployment
* Review new task assignments
* Discuss pending blockers and integration support

**Key Discussion Points**
* Chandana recently joined the backend team and is setting up her local environment.
* Satvik is working on Issue 43 – Personal Info API and needs to check Lambda deployment and integration testing.
* Sakshi is investigating Issue 165 – Profile Photo Upload because the upload error is still occurring.
* Profile Preferences API deployment and code merging are pending.
* Frontend support is needed for integration testing.
* Pending backend API tasks need to be reviewed before creating or assigning new issues.
* AWS access is required to verify the Lambda function.

**Decisions**
* Developers should complete testing before moving tasks forward.
* Code must be reviewed before merging into the dev branch.
* Team members should contact the relevant leads for integration and access support.
* New tasks will be assigned after current priorities are reviewed.

**Next Steps**
* Complete testing and Lambda verification for Issue 43.
* Investigate and fix the upload issue in Issue 165.
* Follow up on Profile Preferences deployment and code merging
* Coordinate with the frontend team for integration testing.
* Follow up on AWS access and pending API task details.



October 7th 2026 @4PM PST

**Meeting Lead** :- Kalpana Santhanam

**Attendees** :- Bhumi Kakade, Lakshmi Hatte, Likhita Satvik, Akshaj Kurra

**Agenda**
* Review progress on current issues
* Discuss new task assignments
* Check pending PRs and code reviews
* Review developer onboarding and task tracking

**Key Discussion Points**
* Satvik completed the beginner task and is ready for a new assignment.
* Lakshmi is working on Issue 189 and plans to raise a PR soon.
* Coding for Issue 118 is completed, and the PR has been raised.
* Pranshu and Akshay are assigned to Issue 198 and are working on clarifications.
* Issue 85 requires coordination between the Volunteers and Request microservices for integration.
* Pending tasks need to be identified and created based on the shared Excel sheet.
* Completed work needs to be reviewed and validated.
* Developer assignments and task status need to be tracked regularly.

**Decisions**
* New tasks will be assigned after developers complete the beginner task and setup.
* Pending tasks will be created and assigned based on the shared Excel sheet.
* Completed work will be reviewed and validated before closure.
* Teams will coordinate on task assignments and integration dependencies.

**Next Steps**
* Raise the PR for Issue 189.
* Follow up on clarifications for Issue 198.
* Coordinate frontend and backend work for Issue 85.
* Create and assign pending tasks to available developers.
* Review completed work and identify tasks requiring validation.
* Update the project tracker with developer assignments and task status.


<html><head></head><body><h2><strong> 5th October 2026</strong></h2><h3><strong>Meeting Lead</strong></h3><p>Bhumi Kakade</p><h3><strong>Attendees</strong></h3><p>Bhumi Kakade, Shivani Chouksey, Sakshi, Nikita, Satvik, Kevin, Likitha, Rayaan</p><h3><strong>Agenda</strong></h3><ul><li><p>New volunteer onboarding and GitHub access</p></li><li><p>Issue assignments and progress updates</p></li><li><p>API list and microservice task clarification</p></li><li><p>Pull request and testing process</p></li><li><p>Timesheet submission and supervisor details</p></li></ul><h3><strong>Key Discussion Points</strong></h3><h4><strong>1. New Volunteer Onboarding and GitHub Access</strong></h4><ul><li><p><strong>Nikita:</strong> Recently joined. Submitted the GitHub access form and is awaiting access. She is reviewing <strong>Issue #64</strong> (beginner-level) and will start working once access is granted. She was advised to attend the Friday backend volunteer meeting to learn about the architecture and the volunteers page feature.</p></li><li><p><strong>Satvik:</strong> Submitted the access form and is awaiting access. He is going through <strong>Issues #24 and #64</strong>. He has Java experience through coursework only and was advised to start with the beginner tasks to get familiar with the IDE and documentation.</p></li><li><p><strong>Kevin:</strong> Joined on Saturday (first meeting). Background in AI engineering, backend development, and Python. He was advised to raise GitHub access requests (a separate request per repository) for Data Engineering and Gen AI. Access usually takes 1–2 days.</p></li><li><p>Volunteers who do not receive access within two days should message <strong>Kirti (HR)</strong> through the organization group.</p></li><li><p>GitHub is open source: anyone can view repositories, but check-ins, PRs, and task assignment require collaborator access.</p></li><li><p>Volunteers can review the code and architecture page locally while waiting for access.</p></li><li><p>Volunteers should focus on up to <strong>two groups</strong> (e.g., Data Engineering and Gen AI) and add more only if they have capacity.</p></li></ul><h4><strong>2. Team Assignments</strong></h4><ul><li><p>The volunteer and request backend services are Java-heavy. Python volunteers are better suited to the <strong>Data Engineering</strong> group.</p></li><li><p><strong>Bhumi</strong> will add Kevin to the Data Engineering group.</p></li><li><p><strong>Sanadesai</strong> is the point of contact for Data Engineering/Python tasks.</p></li><li><p>Bhumi handles Java-based volunteer services.</p></li><li><p>Team leads posted by Rao: <strong>Sanadesai, Sahil, Mani, and Vignesh</strong>.</p></li><li><p>Volunteers should stay in contact with their team lead for task assignment and ask for new tasks once the current one is done.</p></li><li><p>Kevin's offer letter mentions <strong>Java, Python, Kafka, AWS, and Gen AI</strong>. He was advised to start with two areas and expand later.</p></li></ul><h4><strong>3. API List and Microservice Tasks</strong></h4><ul><li><p>The API list shared by the lead PM is the only reference document available. Developers are being assigned to the issues in it.</p></li><li><p>Some issues from the API list do not exist in the repository yet.</p></li><li><p>Some of the code was written by previous developers who have left. Bhumi needs to check with <strong>Rashmi and Onam</strong> which tasks already exist, whether new issues are needed, and whether existing code can be reused.</p></li><li><p>Some developers are ready to integrate, while others are awaiting PR review.</p></li><li><p>A full update on who is working on what is due by <strong>Friday</strong>.</p></li></ul><h4><strong>4. Issue #141 – Profile Preferences Page: Sakshi</strong></h4><ul><li><p>The task was assigned by <strong>Pallavi</strong> (former PM, no longer with the organization).</p></li><li><p>Coding is complete and the Lambda is deployed from her JAR file. API Gateway resources are created.</p></li><li><p>The code is currently in her own branch.</p></li><li><p>Testing and frontend integration are pending. <strong>Rashmi</strong> is yet to confirm with the frontend team.</p></li><li><p>Sakshi is ready to pick up another issue.</p></li></ul><h4><strong>5. Testing and PR Process</strong></h4><ul><li><p>The test branch is local and can be merged without approval.</p></li><li><p>Before merging to the Dev branch, raise a PR and assign leads as reviewers.</p></li><li><p><strong>Do not merge until review comments are received.</strong></p></li></ul><h4><strong>6. Timesheet Submission</strong></h4><ul><li><p>The timesheet link is shared on Monday mornings and must be submitted before the end of Tuesday.</p></li><li><p>Record the previous week's work, including GitHub ID and task details.</p></li><li><p>Volunteers waiting for access or reading documentation should also record that work.</p></li><li><p>The first week after joining is not penalized.</p></li><li><p>Consecutive missed submissions will result in a warning.</p></li></ul><h4><strong>7. Supervisor Details (Portal)</strong></h4><ul><li><p>Rao has asked volunteers <strong>not to use his name as supervisor</strong>.</p></li><li><p>The guidance is to enter the person leading or reporting to you.</p></li><li><p>Volunteers should confirm the supervisor with their respective team lead.</p></li><li><p>For volunteer (Java) work, contact <strong>Bhumi or Rashmi</strong>.</p></li><li><p>Satvik can enter <strong>Bhumi's</strong> name.</p></li><li><p>Rao will be asked to clarify the supervisor details in the Friday meeting.</p></li></ul><h4><strong>8. Meeting Schedule</strong></h4><ul><li><p>Volunteer team meeting: Every <strong>Wednesday</strong></p></li><li><p>Backend volunteer meeting: Every <strong>Friday</strong></p></li></ul><h3><strong>Action Items</strong></h3>
Action Item | Owner
-- | --
Follow up with HR/Kirti if GitHub access is not received in 2 days | Nikita, Satvik, Kevin
Raise GitHub requests for Data Engineering and Gen AI repositories | Kevin
Continue working on Issue #64 once access is granted | Nikita
Continue reviewing Issues #24 and #64 | Satvik
Add Kevin to the Data Engineering group | Bhumi
Contact Sanadesai for Data Engineering tasks | Kevin
Review volunteer code and architecture page; contact Bhumi for task assignment | Kevin
Follow up with Rashmi on API testing and frontend integration (Issue #141) | Sakshi
Raise PR and get lead review before merging to Dev | Sakshi
Check with Rashmi and Onam on existing API issues and code reuse | Bhumi
Provide update on microservice/API tasks by Friday | Bhumi
Clarify supervisor details with Rao in the Friday meeting | Bhumi / Shivani
Submit timesheets before end of Tuesday each week | All volunteers

<h3><strong>Next Steps</strong></h3><ul><li><p>Complete GitHub access and onboarding for new volunteers.</p></li><li><p>Assign tasks to new volunteers once access is available.</p></li><li><p>Complete testing and frontend integration for Issue #141 and assign Sakshi a new issue.</p></li><li><p>Resolve which API list issues already exist and which need to be created.</p></li><li><p>Confirm supervisor details with Rao.</p></li><li><p>Continue timesheet and attendance tracking.</p></li></ul></body></html>



##September 23, 2026 - 4PM PST

## Meeting Lead: Bhumi Kakade

**Attendees : Bhumi Kakade, Sakshi Wadaskar, Rayaan, Lakshmi Hatte

**Agenda**
* Review progress on current issues
* Discuss testing and pending updates
* Review new issue assignments
* Discuss timesheet and task follow-ups

**Key Discussion Points**
* Sakshi is waiting for Rashmi to test the API and provide feedback.
* Sakshi is currently blocked on the API update and can pick another issue if available.
* Lakshmi is working on Issue 189 and is currently completing the testing portion.
* Issue 74 is pending developer review.
* Rayaan reviewed Issue 64 and went through the existing code.
* Timesheet submission was discussed, and members were reminded not to miss submissions.

**Next Steps**
* Follow up with Rashmi on API testing.
* Complete testing for Issue 189.
* Get developer review for Issue 74.
* Attend Rao’s Friday meeting and clarify Issue 64 requirements.
* Ensure timesheets are submitted regularly.

## September 16, 2026

### Meeting Lead
Bhumi Kakade

### Attendees
Bhumi Kakade, Shivani Chouksey, Rayaan, Yashvi, Lakshmi, Aditi Sahu

### Agenda
- New volunteer onboarding and GitHub access
- Issue assignments and progress updates
- Pull request review status
- Attendance tracking
- Backend team meeting and next steps

### Key Discussion Points

#### 1. New Volunteer Onboarding
- **Rayaan:** GitHub access has been provided. He was assigned **Issue #64** as a beginner-level task and will provide an update upon completion.
- **Yashvi:** GitHub access is pending. She was advised to contact HR and reach out to **Kirti** through the organization group to initiate the access process.
- **Aditi Sahu:** Recently joined the team and is awaiting GitHub access. She was advised to contact HR through WhatsApp and complete the required onboarding process.

#### 2. Issue and Pull Request Updates
- **Lakshmi** has started working on **Issue #189**.
- Previous work includes **Issues #74 and #118**.
- **Issue #118:** The PR requires two reviewers before being merged into the QA branch. Lakshmi will follow up with the appropriate reviewers.
- **Issue #74:** The PR has been raised to Dev and requires two code reviewers.
- Bhumi will coordinate with **Kalpana** regarding additional issues that can be assigned to the new volunteers.

#### 3. Backend Team Meeting
- The backend team has a weekly meeting every **Friday at 10:00 AM PST**.
- Aditi was asked to attend the Friday meeting.
- **Rao** will provide an overview of the **Scion architecture** during the meeting.

#### 4. Attendance Tracking
- Attendance will be monitored to identify inactive volunteers.
- Volunteers who consistently miss meetings while continuing to submit timesheets will be identified and reported to **Jeevan**.

### Action Items

| Action Item | Owner |
|---|---|
| Complete Issue #64 and provide an update | Rayaan |
| Complete GitHub access process | Yashvi |
| Continue work on Issue #189 | Lakshmi |
| Follow up on required PR reviewers for Issues #74 and #118 | Lakshmi |
| Coordinate with Kalpana regarding issue assignments | Bhumi |
| Complete GitHub onboarding | Aditi Sahu |
| Attend Friday backend meeting at 10:00 AM PST | Aditi Sahu |
| Prepare MoM and maintain attendance | Shivani Chouksey |

### Next Steps
- Complete GitHub access and onboarding for new volunteers.
- Assign appropriate issues once access is available.
- Follow up on pending PR reviews.
- Continue monitoring volunteer attendance and engagement.
- Aditi to attend the Friday backend meeting for the Scion architecture overview.
***

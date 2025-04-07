# Welcome to the Volunteer Microservices Wiki!  

**Purpose:**  
This page is designed to document weekly check-in updates where team members share what they worked on, what they are working on, and any blocks they’re facing, keeping everyone aligned, improving collaboration, and removing roadblocks to ensure smooth progress and project transparency.

---

## Table of Contents  
- Every Wednesday at 4:00 PM PST our Volunteer Microservices meeting is scheduled.   

---

<details>
<summary>March 19, 2025 @4pm PST</summary>

### Time:  
- 11 AM - 11:20 AM (20 minutes) 

### Meeting Lead:  
- Dattatreya Badugu

Attendees:
Rao Bhethanabotla, Kavyasree Bommakanti, Sai Charan Reddy, Chirayu Sanghvi.

Topics Discussed:
* Issue #46 / PR #60 – Dual DB Support Based on User Location
* Architecture designed to route users to EU or Non-EU databases based on region, ensuring compliance.
* Current implementation: AWS Lambda handles region-based routing logic.
* Migration roadmap from temporary application.properties to AWS System Parameter Store, and eventually to AWS AppConfig.
* Comparison between System Parameters and AppConfig in terms of cost, encryption, and dynamic updates.
* Discussion around using Elasticache as a central cache to store dynamic config like DB URLs to avoid hardcoding and optimize container performance.
* Emphasis on eventual scale, support for container-based deployment via Kubernetes.
* Encouraged adherence to code architecture used in the request microservice (interface + implementation pattern).
* Tools like Kiali and Jaeger mentioned for distributed tracing and observability in future containerized environments.

Action Items:
* Sai Charan Reddy to finalize PR #60 — includes implementation and testing of dynamic DB routing logic using JWT-based region selection.
* Chirayu to handle central configuration management — implement dynamic fetching of DB config using Elasticache or AWS System Parameter Store to support scalability and avoid hardcoding.
* Chirayu & Sai Charan to align the volunteer microservice architecture with the existing request microservice pattern (interface + implementation structure for Lambda APIs).
* Team to explore and plan integration of distributed tracing tools (e.g., Kiali, Jaeger) for better observability and debugging.
* Decision to be finalized on config storage strategy: Elasticache vs. AWS System Parameters, balancing performance, cost, and security.



<details>
<summary>March 26, 2025 @4pm PST</summary>

### Time:  
- 4 PM - 4:45 PM (45 minutes) 

### Meeting Lead:  
- Dattatreya Badugu
March 26 @ 4pm PST (MOM)

Attendees: Rao K Bhethanabotla, Kavyasree Bommakanti, Sheffali Rawat, Amulya Jampala, Abhinav, Ramya Udathaneni,Dattatreya Badugu.

Topics Discussed:
* Region-Based Government ID Storage in AWS S3: The core discussion focused on the backend architecture for storing Government ID files based on user region (EU vs Non-EU). While the frontend logic is already complete, the backend will handle routing uploads to appropriate AWS S3 buckets — Saayam Ireland Pvt for EU users and Virginia Pvt for Non-EU users. All other general data will go to Virginia. The routing process will involve Route 53 and API Gateway, with added support for failover handling via the Ireland region. The final S3 file URL will be stored in PostgreSQL under the user's profile.

* PostgreSQL Integration: After successful file upload, the generated S3 URL will be stored in the PostgreSQL DB under the respective user’s record.

Action Items:

* Implement region-based backend logic for Government ID uploads: Work is underway to finalize the backend logic that will process uploads, determine the user's region (EU/Non-EU), route files to the appropriate AWS S3 bucket, and store the resulting S3 URL in PostgreSQL.

* Set up and monitor infrastructure for secure routing and failover: The DevOps team will configure and monitor Route 53 with API Gateway for secure traffic routing, including handling failovers through the Ireland region. Progress is being tracked via GitHub Issue #65 on the Kanban board.

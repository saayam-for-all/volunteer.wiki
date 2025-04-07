Time:
March 26, 2025 — 4:00 PM PST
Meeting Lead:
Dattatreya Badugu
Attendees:
Rao K Bhethanabotla, Kavyasree Bommakanti, Sheffali Rawat, Amulya Jampala, Abhinav, Ramya Udathaneni,Dattatreya Badugu.

Topics Discussed
* Region-Based Government ID Storage in AWS S3:
The core discussion focused on the backend architecture for storing Government ID files based on user region (EU vs Non-EU). While the frontend logic is already complete, the backend will handle routing uploads to appropriate AWS S3 buckets — Saayam Ireland Pvt for EU users and Virginia Pvt for Non-EU users. All other general data will go to Virginia. The routing process will involve Route 53 and API Gateway, with added support for failover handling via the Ireland region. The final S3 file URL will be stored in PostgreSQL under the user's profile.

* PostgreSQL Integration:
After successful file upload, the generated S3 URL will be stored in the PostgreSQL DB under the respective user’s record.

Action Items: 
* Implement region-based backend logic for Government ID uploads:
Work is underway to finalize the backend logic that will process uploads, determine the user's region (EU/Non-EU), route files to the appropriate AWS S3 bucket, and store the resulting S3 URL in PostgreSQL.
 
* Set up and monitor infrastructure for secure routing and failover:
The DevOps team will configure and monitor Route 53 with API Gateway for secure traffic routing, including handling failovers through the Ireland region. Progress is being tracked via GitHub Issue #65 on the Kanban board.
 


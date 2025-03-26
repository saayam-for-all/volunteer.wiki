### Date & Time:
* Attendees:
* Topics Discussed:
* Action Items:

 Meeting #1 - MOM 
Date & Time:
March 19, 2025 @4pm PST 

Attendees:
Rao Bhethanabotla, Kavyasree Bommakanti, Sai Charan Reddy, Chirayu Sanghvi, Dattatreya Badugu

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

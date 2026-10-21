# Overview
This document describes the workflow used to identify, assign, and notify Lead Volunteers for newly created Help Requests.

# High-Level Workflow Summary

```mermaid
flowchart TD

    A[Help Request Created]

    A --> B{Creator can be<br/>Lead Volunteer?}

    B -->|Yes| C[Assign Creator as Lead Volunteer]
    C --> Z[End]

    B -->|No| D[Start Lead Volunteer Discovery Process]

    D --> E{Natural Calamity?}

    E -->|Yes| F[Validate Event using Generative AI Service]
    F --> G[Determine R1 and R2 Radius Values]
    G --> H[Perform Location-Based Search via Spatial Microservice]

    E -->|No| I{Request Type}

    I -->|Remote| J[Search Volunteers using Volunteer Microservice]
    I -->|In Person| H

    H --> K[Find Volunteers by Help Category]
    J --> K

    K --> L{Exact Category Match Found?}

    L -->|Yes| M[Matching Volunteers Identified]

    L -->|No| N[Perform Hierarchical Category Matching]
    N --> O[Remove Last Category Level]
    O --> P[Search Again]
    P --> M

    M --> Q[Filter by Language Preference]

    Q --> R[Filter by Gender Preference]

    R --> S[Filter by Age Criteria]

    S --> T[Generate Final Candidate List]

    T --> U[Send Notifications to Potential Lead Volunteers]

    U --> Z[End]
```

The process supports multiple scenarios, including:
* Creator-designated Lead Volunteers
* Automatic Lead Volunteer discovery
* Natural calamity requests
* Remote and In-Person requests
* Category-based volunteer matching
* Beneficiary profile-based filtering
* Lead Volunteer notification

# 1. Creator-Assigned Lead Volunteer
During Help Request creation, a volunteer user may indicate that they are willing to serve as the Lead Volunteer for the request.
## UI Behavior

The "Can you be the Lead Volunteer?" field is displayed differently based on the user's role:

<html>
<body>
<!--StartFragment--><html><head></head><body>
User Type | Available Options
-- | --
Volunteer | Yes / No
Non-Volunteer | No Only

</body></html><!--EndFragment-->
</body>
</html>

## Processing Logic

If the creator selects Yes:

    1. The creator is automatically assigned as the Lead Volunteer.
    2. No volunteer search is performed.
    3. No notification workflow is initiated for lead volunteer discovery.

This represents the shortest execution path in the process.

# 2. Automatic Lead Volunteer Discovery
If a Lead Volunteer is not provided by the creator, the system must identify potential Lead Volunteers through the volunteer matching process.
The workflow begins by evaluating the request type and request characteristics.

# 3. Natural Calamity Validation
Certain help requests may be associated with natural calamities such as:
* Floods
* Hurricanes
* Tornadoes
* Earthquakes
* Wildfires
* Severe storms
Because such requests can potentially be used for spam or misinformation, an additional validation step is performed.
## Validation Process
1. The request is submitted.
2. The system invokes the Generative AI validation service.
3. The AI service cross-checks publicly available information and recent events.
4. The system verifies whether the reported calamity is likely legitimate.
## Successful Validation
If the event is confirmed:
The system determines disaster-specific radius values:
* R1 - Exclusion Radius
* R2 - Candidate Search Radius
## Radius Definitions
### R1 - Exclusion Radius
Volunteers located within R1 are excluded from consideration.
Reason:
These volunteers may themselves be impacted by the calamity and should not be burdened with additional responsibilities.
### R2 - Search Radius
The outer radius used to identify potential volunteers.
### Search Area
Eligible volunteers are identified within:
R1 < Volunteer Distance <= R2

This creates a search ring around the affected area.
## Service Ownership
This location-based search is handled by the Spatial Microservice.

# 4. Request Type Evaluation
## Remote Requests
For requests marked as Remote:
   * Geographic location is not relevant.
   * Volunteers can be located anywhere in the world.
### Service Used
Volunteer Microservice
Responsibilities:
   * Category matching
   * Volunteer filtering
   * Candidate retrieval
## In-Person Requests
For requests marked as In Person:
   * Geographic proximity is required.
   * Location-based searching must be performed.
### Service Used
Spatial Microservice
Responsibilities:
   * Volunteer geospatial search
   * Radius calculations
   * Distance-based filtering

# 5. Help Category Matching
After candidate volunteers are identified, the system performs category matching.
## Exact Match First
The system first searches for volunteers whose registered help categories exactly match the Help Request category.
Example:  
Request Category:
1.2.3.4

## Hierarchical Fallback Matching
If no volunteers are found, the system progressively broadens the search by moving up the category hierarchy.
Example:  1.2.3.4

Fallback sequence:
1.2.3.4
1.2.3
1.2
1

At each step the last hierarchy level is removed and the search is retried.
This approach increases the likelihood of finding volunteers with relevant skills while still maintaining category relevance.

# 6. Beneficiary Profile Filtering
Once category-matched volunteers are identified, the candidate list is refined using beneficiary preferences and profile attributes.
The filtering is applied in the following order.
## 1. Language Preference
Priority is given to volunteers who can communicate in the beneficiary's preferred language.
Examples:
  * English
  * Spanish
  * Hindi
  * Telugu
  * Arabic
## 2. Gender Preference
Where applicable, the system considers beneficiary gender preferences and volunteer gender information.
## 3. Age Preference
The system evaluates age-related criteria and volunteer suitability based on beneficiary requirements.

# 7. Candidate Lead Volunteer List
After all matching and filtering stages are completed, the system produces a list of qualified candidates.
The resulting list represents the most suitable potential Lead Volunteers for the Help Request.
Each candidate satisfies:
  * Location requirements (when applicable)
  * Category requirements
  * Beneficiary preference requirements
  * Request-specific constraints

# 8. Notification Process
The final list of qualified Lead Volunteer candidates is sent to the notification service.
The notification service sends alerts through the configured communication channels, which may include:
  * Mobile push notifications
  * SMS
  * Email
  * In-app notifications
Volunteers may then review the request and respond accordingly.
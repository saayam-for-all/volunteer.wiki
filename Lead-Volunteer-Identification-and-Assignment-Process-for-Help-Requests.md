# Overview
This document describes the workflow used to identify, assign, and notify Lead Volunteers for newly created Help Requests.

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
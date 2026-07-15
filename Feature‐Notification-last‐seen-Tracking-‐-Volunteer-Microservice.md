 ## Requirement Summary:
The system must track when a logged‑in user last viewed the Notifications Page.
This timestamp acts as a watermark that helps the backend determine which notifications are new for the user.

Key Requirement
* Create a new table that stores:
   userId

* watermark timestamp (GMT) representing the last time the user saw the notifications page.

* Timestamp must be stored in GMT.

* Front-end will poll the backend API periodically.

* Backend must use the stored watermark timestamp to return new notifications.

##  High-Level Architecture:


<img width="581" height="931" alt="Notification_Lastseen_Tracking drawio" src="https://github.com/user-attachments/assets/0acd7307-70e1-427b-9bc9-17ee5889fa85" />

## Technical Components
## NotificationController
  * Accepts the Last-Seen API request.
  * Validates the incoming request.
  * Delegates processing to the service layer.
  * Returns the operation status to the client.



## Sequence Flow
### Last-Seen Update Flow
User opens notifications page

Front-end calls /notification/last-seen

Controller → Service → Repository

GMT timestamp stored

Boolean returned

## New Notifications Fetch Flow
Front-end polls /notification/list

Backend retrieves the watermark

Backend filters notifications using a watermark

Returns only new notifications

## Validation & Error Handling
  Validation:

    1. userId must not be null

    2. userId must be numeric

    3. Optional: verify user exists

  Error Handling:

    |     Code     |    Scenario              |
    |--------------|--------------------------|
    |     400      |   Missing userID         |
    |     400      |   Invalid userID         |
    |  Any Failure | Unexpected Exception     |
 


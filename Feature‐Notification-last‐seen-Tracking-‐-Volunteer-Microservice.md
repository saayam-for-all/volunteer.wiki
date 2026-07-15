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



## Technical Components
### NotificationController

   Accepts POST request

   Validates userId

   Delegates to service

   Returns NotificationStatusResponse

### DTOs
   NotificationRequest

    Long userId

  NotificationStatusResponse

    boolean success

### NotificationStatusService
    boolean saveLastSeen(NotificationRequest request);

  NotificationStatusImpl:

    Generate GMT timestamp --> Save/Update Watermark record -->Validation Handling -> Handle exceptions.-->Return Boolean

Notification Repository:
    CRUD Operations ->QueryBy userId ->Update existing watermark timestamp

Watermark Logic (Determining New Notifications)
When the front-end polls:

Backend retrieves last_seen_gmt for the user.
notification.created_at > last_seen_gmt

These notifications are returned as new.

Backend fetches notifications where:

Code
notification.created_at > last_seen_gmt
These notifications are returned as new.

This ensures accurate unread notification counts.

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
 


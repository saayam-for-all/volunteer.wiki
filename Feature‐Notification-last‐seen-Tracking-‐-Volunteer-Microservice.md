 ## Requirement Summary:
The system must track when a logged‑in user last viewed the Notifications Page.
This timestamp acts as a watermark that helps the backend determine which notifications are new for the user.

Key Requirement
* Using existing user_notification_status table that stores:
   userId

* watermark timestamp (GMT) representing the last time the user saw the notifications page.

* Timestamp must be stored in GMT.

* Front-end will poll the backend API periodically.

* Backend must use the stored watermark timestamp to return new notifications.

## High-Level Architecture:


<img width="581" height="931" alt="Notification_Lastseen_Tracking drawio" src="https://github.com/user-attachments/assets/0acd7307-70e1-427b-9bc9-17ee5889fa85" />

## Technical Components
## NotificationController
  * Accepts the Last-Seen API request.
  * Validates the incoming request.
  * Delegates processing to the service layer.
  * Returns the operation status to the client.

## NotificationStatusService
  * Processes the last-seen update request.
  * Generates the current GMT timestamp.
  * Determines whether to create or update the user's watermark.
  * Handles business validation and exception handling.
  * Returns the success status.

## NotificationRepository
  * Retrieves the watermark record by userId.
  * Creates a new watermark record if one does not exist.
  * Updates the existing watermark timestamp.
  * Performs database CRUD operations.
## Database
  User_notification_status table

    |     Column        |    Description                         |
    |--------------     |-------------------------------------   |
    |     user_id       |   Unique Identifier for 
                            the user                             |     
    |  last_accessed_at |   GMT timestamp representing
                            when the user last viewed 
                            notifications              
 
## Notification Lookup Logic
  When retrieving notifications, the backend uses the stored watermark to identify new notifications.
   notification.created_at > last_seen_gmt
  Only notifications created after the stored timestamp are returned.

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
    |  logs+500    |   Database Exception     |
    |  Any Failure | Unexpected Exception     |
 

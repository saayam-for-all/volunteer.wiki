 ## Requirement Summary:
1. The system must track when a logged‑in user last viewed the Notifications Page. This timestamp serves as a watermark to help the backend determine which notifications are new to the user.
2. Calculate the total number of new notifications. Split the current page notifications into separate JSON collections for new and old notifications.

## High-Level Architecture:

<img width="1072" height="552" alt="Saayam-Volunteer-NotificationService" src="https://github.com/user-attachments/assets/55c587a2-5d2d-491f-8d09-65ad03e857cb" />

## Key Requirements:
Implement this into three different API's.
* API to return the count. This will display the red badge on the bell icon.
* API to return the notifications and display them on the pagination request
* API to Watermark the Timestamp.

### High-level design for APIs:

The first API is to return the notification count. 

-> Query the watermark table for the userId to get the timestamp.
-> newNotificationCount = Count(notifications where notificationTimestamp > watermarkTimestamp)
-> Returns the notification count in the response.

### Endpoint 1: GET api/notifications?userId=12345

Sends userID in request
Query the watermark table using the logic to get the new notification count.
Return the new notification count in the response.

Request: UserId

Response :
{totalNotificationsCount
TotalNewNotificationsCount}

Second API is to return the notifications count & new and old notifications . 

-> Validate userId and page

-> Query the watermark table for the userId to get the timestamp

-> Query the database for the notifications sorted by createDttm DESC
			filter and return the rows from rowStart to rowEnd
-> Use the WaterMarkTS to categorize the old and new notifications

-> Return the response as seperate JSON responses for old and new notifications.

### Endpoint 2: GET api/notifications?userId=12345&rowStart=0&rowEnd=10

Logic:

-> WaterMarkTS : Query the watermark table for the userId to get the timestamp

-> query the database for the notifications sorted by createDttm DESC
	filter and return the rows from rowStart to rowEnd

-> Use the WaterMarkTS to categorize the old and new notifications

-> totalNotificationsCount: Run the count Query for the notifications

-> TotalNewNotificationsCount: number of new notifications

Request - userId, rowStart, rowEnd

Response (return as one Json object)
	{
  "notifications": [
    {
      "notificationStatus": "new",
      "notificationType": "Help",
      "totalCount": 100,
      "newNotificationsCount": 0
    },
    {
      "notificationStatus": "old",
      "notificationType": "Volunteer Match",
      "totalCount": 100,
      "newNotificationsCount": 0
    }
  ]
}

### Endpoint 3: POST api/notifications/lastseen

-> Watermark timestamp (GMT) representing the last time the user saw the notifications page.

-> Timestamp must be stored in GMT in the user_notification_status table

-> Backend must use the stored watermark timestamp and return new notifications.

Called when the user views notifications.

Logic:
    determine currentTS, convert it to GMT, and save it to the table for the userId

Request - userId
	
Response:
   return true/false

Repository
Handles DB operations → update/fetch watermark.

Error Handling
Consistent 400/500 responses.

Failure:
HTTP 400 → missing or invalid userId
HTTP 500 → database or unexpected error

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
 

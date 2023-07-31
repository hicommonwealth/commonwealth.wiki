# Notifications Refactor

- Idea is Notification always remain functional during refactor
- AWS is used for sending push notification in phase 1

## Refactor Suggestions

**Assumption:**
- All existing tables would be there
  - Notification
  - NotificationRead
  - Subscription
  - NotificationCategory


1. **Remove Offset column - NotificationRead**
   - this is a real source of bottleneck 
   - it will simplify insert notification
   - Reuse existing or new test to verify existing functionality
   - Performance test viewSubscription/viewNotification to assess impact on performance from removing this column

1. **Subscriptions**
   - Abstract Subscription Management Logic to new manager
   - introduce named queries, 
   - and refactor current request handler to call subscription manager instead of inline subscription changes

1. **EmitNotification**
 - EmitNotification - is called at end of request handler asynchronously without await to let it process in background
 - Current Responsibility
    - CreateNotification
    - CreateNotificationPerUser
    - Send Emails, Send Websocket
  - New Responsibility
    - CreateNotification - Post message to RabbitMQ
    - New Subscription will make DB call to CreateNotificationPerUser after listing users
    - Post single message to RabbitMQ to be consumed by three or more workers
    - All workers will pull out Notification generate per user from Database
       - Enrich notification with thread/comment body & title
       - Email Worker - Send Email - use email
       - Websocket Main server - read back by main server to push in-app notifications to online users
       - Push Notification Worker - Post enrich message to SNS - use AWS topic ARN to post message

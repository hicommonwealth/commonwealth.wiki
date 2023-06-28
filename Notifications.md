## Current Setup

### Supported User Scenarios
- Get Notifications
- Get Unread Notifications
- Get Subscriptions
- User don't subscribe to anything, system decides what user should be subscribed too.
- User can un-subscribe
- System subscribe user eg. new entity/object is created - based on user joined communities, and his role like admin - he will get subscribed to new object
- System un-subscribe user when his role changes - eg. he is no longer admin so he should not be sent admin level notification

### Database Schema
When new object/entity is created in system like new thread, new comment, new reaction etc, we assign a unique object id to that object/entity.

- Subscriptions - maps every user to object_id
- Notifications - stores all event which should be notified to platform users if they are subscribed
- NotificationsRead - maps notifications to subscription & user


### Current Implementation

## Request to create some new object in system
Let's walk through scenario:
Create new thread
```
...create new thread business logic
...manage subscription business logic
...emitNotification
```

## Subscriptions
- Subscriptions logic is co-located with business logic of app, in some scenarios it impacts performance as well if done in blocking way


## Emit Notification
Broadly speaking it has 3-4 steps
- createNotification
- createNotification per user - fanout - join subscription & notifications - to find what user(s) should be notified
- sendEmail(s) to notify users in step 2
- push notifications to online users

## Websocket - push notification for online user(s)
- it utilizes socket.io to broadcast message to user
- a new room is created for every old/new object in system
- push notifications to online users via websockets 
   - every online user is subscribed to objects, based on which he will be subscribed to a room for that object_id
   - a message get published to room which get broadcasted to all room subscribed users


## Limitations 
- Managing Subscription is low level
   - it is very low level customized works directly with subscription instead of subscription manager
   - **Proposed Solution:** We should create high level subscription manager rather than dealing with each subscription(s) at row level
      - Subscription Manager - will be configurable, and will provide re-usable functionality between events
      - It can be off-loaded to separate worker as well
- emitNotifications is overloaded 
   - Everything is processed on main server - send-email, push-notification 
   - **Proposed Solution:** It can off-load few of these task(s) to worker nodes
- createNotification per user 
   - fanout step is super slow, it can take as long as 4-10 mins for this query to complete
   - **Proposed Solution:** its one of slowest query in database and hogs database connection
- NotificationRead 
   - it has grown to 20million rows, is very slow to work even for basic get queries 
   - **Proposed Solution:** it can benefit from some archiving strategy
- `viewSubscriptions` 
   - is slow & frequently called 
   - **Proposed Solution:** pulling 11.2MB of un-necessary data - should be optimized
- Manage Subscriptions UI screen
   - it try to list all the threads, all comments, all reactions for user to un-subscribe.
   - User should not be dealing with all combinations of all comments, all threads he is subscribed too
   - **Proposed Solution:** we should increase the granularity of data displayed to user - by using hierarchy in objects thread_id, comment_id, chain, author_id etc 
- Socket.io room management
  - creating too many rooms doesn't seem like a good strategy and constantly maintain them as new room and subscribe all associated user
  - **Proposed Solution:** one websocket per user is still maintained - at current level of online users - we can easily loop through users
- Maintaining offset for user(s) in NotificationsRead
  - Maintaining this offset result(s) in a very slow/messy insert query
  - Offset is prone to race condition - i have seen duplicates in database
  - Currently Notification(s) read has foreign key connection(s) to notification & subscription
     - imagine delete subscription - should we recompute offset/maintain it on on-goin basis?
  - Offset has no use if users queries only read/ only unread Notification(s)
  - **Proposed Solution:** Benefits of offset doesn't justify, with good archiving strategy table would be smaller and queries would be faster anyways


## Proposed Archtitecture 

<img width="522" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/22185fdd-77f8-44d1-b022-70a05e203ce3">


## Implementation
- Event(current notification)
- Notification(current NotificationRead)

### Kafka as queueing solution
- RabbitMQ vs Kafka - https://www.cloudamqp.com/blog/when-to-use-rabbitmq-or-apache-kafka.html
  - In nutshell, RabbitMQ once message is read its not available for another consumer/subscriber
  - Kafka message(s) are preserved only - it maintains offset for every type of consumer consumer
- https://devcenter.heroku.com/articles/kafka-on-heroku 
- Kafka on heroku is supported natively 
- It can be shared between projects

In simple design, only two Kafka topics are needed 
- one to CDC Event(Notification) 
- other to Notification(NotificationRead)

### flink or beam 
- it can be used to offload worker nodes logic 
- it just provide scalable compute so message can be read once of queue to be processed via beam DAG
- Beam DAG read message>send email, push notification, push main server for websockets

### Higlevel Pipeline with Kafka & Beam
- DB changes => Kafka => processing with flink/beam/or nodejs worker(s)
- Kafka just provide offset management/buffer which can be subscribed
- Kafka provide(s) reliability to system in case of beam failure
- Kafka also provide(s) extensibility it can be subscribed by internal & external service(s) interested in event 


### Schema
- Event Category 
  - (category_id, category_label, new_topic(s), target_user_list) 
  - Configuration Layer - high level classification of how to process event
  - new_topic(s) - rules to abstract new unique object ids to create out of payload
  - target_user_list(s) - query to use to find target user list which should be informed

- Object
  - It is any possible event stream which can be subscribed
  - (object_id, hierarchy,  queries(s), attr_or_fn_to_parse_user_from_payload)
  - attr_or_fn_to_parse_user_from_payload -> list of attributes or custom method to extract user based on payload

- templated_queries
  - templated/reusable queries
  - eg. getAdmins(chain_id) -> extract chain_id from payload
  - eg. getCommenters(thread_id) -> extract thread_id from payload 

- Subscriptions
  - (object_id, include_user_list, exclude_user_list)

- Event 
  - (event_id, payload)
  - should map to event category => topic, target user list

- Notifications - one instance of event to be shared for particular user [event_id, user_id]












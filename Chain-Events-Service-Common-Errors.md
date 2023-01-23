## Could not fetch chain-event service data
```
2023-01-23 06:39:42,925 ERROR [chainSubscriber.ts] Could not fetch chain-event service data
FetchError: request to http://localhost:8080/api/getChainEventServiceData failed, reason: connect ECONNREFUSED 127.0.0.1:8080
@
ClientRequest.<anonymous>()@/home/timolegros/Projects/commonwealth/packages/chain-events/node_modules/node-fetch/lib/index.js:1491:11
  ClientRequest.emit()@events.js:400:28
  Socket.socketErrorListener()@_http_client.js:475:9
  Socket.emit()@events.js:400:28
  emitErrorNT()@internal/streams/destroy.js:106:8
  emitErrorCloseNT()@internal/streams/destroy.js:74:3
  processTicksAndRejections()@internal/process/task_queues.js:82:21
2023-01-23 06:39:42,927 INFO [chainSubscriber.ts] No cached chains. Retrying in 1 minute(s)
```
This error indicates the Commonwealth App API/Server cannot be reached. If you are running chain-events locally and just need to quickly test chain-events with a specific chain consider using the `CHAIN` env var like this: `CHAIN=edgeware yarn start-all`. This will bypass the HTTP request and thus avoid any issues with the CW API. If this solution is not for you then do the following:
1. Check that you have the correct [`CW_SERVER_URL`][1] set.
2. Check that the CW API at the logged URL is active + working.
3. Check CW API logs for any errors.

[1]: https://github.com/hicommonwealth/commonwealth/wiki/Chain-Events%20Environment%20Variables#heroku
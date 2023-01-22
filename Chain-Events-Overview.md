## Servers

The chain-events service is split into 3 different servers as follows.

### ChainSubscriber
- Source of all blockchain data
- Where chain-event listeners (see [Listeners.ts][1]) actually execute

Execution flow:
1. The server queries the CW App API to retrieve the protocols (and their chain) it should be monitoring for events.
2. A listener is started for every retrieved protocol. This means WebSocket connections are opened to all the different blockchains and event listening begins.
3. Listeners receive and process events. This process includes enriching the event with other data, removing unnecessary data, and formatting so that every event adheres to the same [CWEvent](https://github.com/hicommonwealth/commonwealth/blob/master/packages/chain-events/src/interfaces.ts#L98) interface.
4. Once an event is processed it is sent via the [ChainEventsQueue](https://github.com/hicommonwealth/commonwealth/blob/master/packages/common-common/src/rabbitmq/types/index.ts#L74) to the ChainEventsConsumer.

### ChainEventsConsumer

The ChainEventsConsumer consumes messages from the ChainEventsQueue (linked above). Each message is 

### App

A simple express server that currently hosts 2 routes:

- entities: formerly `bulkEntities`, this route fetches entities to be merged with ChainEntityMeta on the client
- events: formerly, `viewChainActivity` retrieves all chain-events for a specific chain

In order to authenticate users the ChainEvents service has the same JWT_SECRET which allows it to decode JWT created by the main service.

## Directory structure/code displacement

- ALL RabbitMQ source code moved to `common-common/src/rabbitmq`
    - includes types, RabbitMQController, RabbitMQConfig, RabbitMQ relevant scripts/helpers, and helpful docs in the [README.md](http://readme.md/)
- RedisCache moved to `common-common/src/`
- Several eventHanders used in the original ChainEventsConsumer script have been moved to the new ChainEvents service ChainEventsConsumer.
- More details soon 😛

## New Classes/Scripts (more details soon 😛)

- ServiceConsumer.ts
- enforceDataConsistency.ts
- getEntitiesWithEvents


[1]: https://github.com/hicommonwealth/commonwealth/blob/master/packages/chain-events/src/Listener.ts
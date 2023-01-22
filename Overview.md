## Servers

The chain-events service is split into 3 different servers as follows.

For specific references of these servers see the README at `packages/chain-events/services/README.md`

### ChainSubscriber

Formerly known as `dbNode.ts` or `ceNode` this server subscribers to various chains and listens for events. It enriches the events with any required data. Once a chain-event leaves this server it should be considered immutable. This is the only server that actually queries various chains.

### ChainEventsConsumer

Using the orginal name, `ChainEventsConsumer`, this server is responsible for 2 main functions:

1. Consume/process chain-events from the ChainSubscriber (same as the old server)
    1. This means running eventHandlers for each of the events it receives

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
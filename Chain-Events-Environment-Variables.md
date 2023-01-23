# Local
- **REPEAT_TIME**
  - Defaults to 1 minute if not set.
  - Not required in production.
  - The number of minutes the ChainSubscriber should wait between requests to the CW app to retrieve the chains it should be listening to. It is currently set to 10 minutes which means every 10 minutes the ChainSubscriber will query the CW App and retrieve all chains that have `has_chain_events_listener` set to True in the `Chains` model.


# Heroku
These environment variables may be set locally but they will have unknown side-effects. Thus it is recommended not to have these set locally unless you know exactly what you are doing.
- **CLOUDAMQP_URL**
  - Required in production
  - The URI of the RabbitMQ instance. This value is usually set automatically by Heroku when a CLOUDAMQP instance is attached to an app.
- **DATABASE_URL**
  - Required in production
  - The URI of the database to connect to. This value is usually set automatically by Heroku when a Heroku Postgres instance is attached to an app.
- **ROLLBAR_SERVER_TOKEN**
  - Required in production
  - The Rollbar token for the appropriate environment/app.
- **CHAIN_SUBSCRIBER_INDEX** <a name="CHAIN_SUBSCRIBER_INDEX"></a>
  - Required in production
  - This value indicates the index of the ChainSubscriber dyno. The index of a ChainSubscriber determines which chains it will listen to. See the [`getChainEventServiceData.ts` query][1] for more info.
- **NUM_CHAIN_SUBSCRIBERS**
  - Required in production
  - 
- **JWT_SECRET**
  - Required in production
  - The JWT secret that is used to generate all user JWTs. Should be set to the exact same JWT secret as the CW App.

# Both

[1]: https://github.com/hicommonwealth/commonwealth/blob/master/packages/commonwealth/server/routes/getChainEventServiceData.ts#L71
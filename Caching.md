
<img width="658" alt="image" src="https://user-images.githubusercontent.com/4791635/235123601-d3cc3342-64b8-48fb-b42c-36c6049490ae.png">

## Cache Opportunities
- **App Route Level responses** eg. query responses to user queries /api/viewGlobalActivity
- **Blockchain Query Responses** - Snapshots/Linked Proposals etc
- **Database Query Responses**

## Caching Consideration
[Amazon General Redis Caching Doc](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis)

- Caching in general can provide performance improvements but does not guarantee correctness.   
As famous saying goes:   
_"There are only two hard things in Computer Science: cache invalidation and naming things."_

- Reading "Stale Data" from cache - can create many hard to find bugs and potential bad persistent data

### Route Level
- Choosing a right TTL could be very important, as app data is highly transactional

- **Caching Namespace:**
   - Global - eg. /api/viewGlobalActivity
   - User Specific - eg. /api/viewUserActivity or /api/status 

- **Hybrid Request Handler** -> Fetch followed by tracking of user activity
  eg. get chain data & record current chain selected by user  - these kind of request handler can only utilize sequelize result caching
```
  const chain = await models.Chain.findOne({ where: { id: req.body.chain } });
  req.user.setSelectedChain(chain);
  await req.user.save();
```

- **Hybrid Data - Generic Data + User specific data**
   - Breakdown hybrid data endpoints eg. `/api/status` is one of most frequently called endpoint
   - `/api/status` contains both large amount of generic data + small amount of user related data eg. its contains subscriptions data, user can join new community and if cache response using random TTL, we will keep showing him 0 communities joined
   - Potential refactoring - Breakdown request to two endpoints
     - /api/status -> to contain only generic app data - which can be cached more effectively at route level
     - /api/user/status -> to contain only user specific data - which can be query

- **Don't break permission model** eg. don't serve cached response to non-logged in user if endpoint needs to be protected for logged in user only
```
if (!req.user) {
    return next(new AppError(Errors.NotLoggedIn));
  }

```

- Don't cache error responses eg. 5XX, 4XX. 
  One good practice to follow for request handler, don't send 200 responses while conveying error message to user.
  Add status==200 or status 2XX check before caching a response

### Blockchain Queries
- These are on-chain requests made via blockchain SDK(s)
  eg. Cosmos SDK - it exposes two endpoints tendermint(rpc) & lcd endpoints against main cosmos chain
- **Immutable Past data** - once queried response can be cached or even persisted for long term
- **Rate Limit** - if we query these blockchain endpoints frequently our app will get throttled and eventually rate limited
- **Slow Response** - some of these endpoints are potentially very slow


### Database Queries
- **Sequelize ORM**
  - Sequelize query & hydrate model objects. It creates new instance of models per new request from app.
  - Hydrated models are then used in business logic processing & appropriate response is returned to user
- **Frequent Find All queries** to less frequently changed data eg. we have 1.5-2K chains
These query might be faster but are fetching large amount of data every time we make query can potentially be cached
```
models.Chain.findAll({
        where: { active: true },
        include: [
          {
            model: models.Topic,
            as: 'topics',
          },
          {
            model: models.ChainNode,
            required: true,
          },
        ],
      })
```

## Cache Strategies
https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html
- **Cache-Aside** (Lazy Loading).   
  - Read cache if data hit else miss
- **Write-Through**. 
  - on updates updates cache too


## Cache Invalidation Techniques
- **TTL based** - can be error prone
- **Write-through** - invalidate related entries on updates to underlying data

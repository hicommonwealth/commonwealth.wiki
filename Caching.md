![Cache Opportunities](https://user-images.githubusercontent.com/4791635/235123601-d3cc3342-64b8-48fb-b42c-36c6049490ae.png)

## Cache Opportunities
- **App Route Level Responses**: For example, query responses to user queries like `/api/viewGlobalActivity`.
- **Blockchain Query Responses**: Snapshots, linked proposals, etc.
- **Database Query Responses**

## Caching Considerations
[Amazon General Redis Caching Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis)

- Caching, in general, can provide performance improvements but does not guarantee correctness.
- As the famous saying goes: "There are only two hard things in Computer Science: cache invalidation and naming things."
- Reading "Stale Data" from the cache can create hard-to-find bugs and potential inconsistencies in persistent data.

### Route Level
- Choosing the right Time To Live (TTL) is important, as app data is highly transactional.
- **Caching Namespace**:
  - Global: e.g., `/api/viewGlobalActivity`
  - User Specific: e.g., `/api/viewUserActivity` or `/api/status`
- **Hybrid Request Handler**: Fetch followed by tracking of user activity. For example, getting chain data and recording the current chain selected by the user. These types of request handlers can only utilize Sequelize result caching.
```javascript
const chain = await models.Chain.findOne({ where: { id: req.body.chain } });
req.user.setSelectedChain(chain);
await req.user.save();
```
- **Hybrid Data - Generic Data + User-specific Data**: Break down hybrid data endpoints. For example, `/api/status` is one of the most frequently called endpoints. It contains both a large amount of generic data and a small amount of user-related data. By breaking down the request into two endpoints, `/api/status` (containing only generic app data) and `/api/user/status` (containing only user-specific data), caching can be applied more effectively at the route level.
- **Don't Break Permission Model**: Don't serve cached responses to non-logged-in users if the endpoint needs to be protected for logged-in users only.
```javascript
if (!req.user) {
  return next(new AppError(Errors.NotLoggedIn));
}
```
- Don't cache error responses (5XX, 4XX). A good practice is to not send 200 responses while conveying an error message to the user. Add a status check (status == 200 or status 2XX) before caching a response.

### Blockchain Queries
- These are on-chain requests made via blockchain SDK(s). For example, Cosmos SDK exposes two endpoints: Tendermint (RPC) and LCD endpoints against the main Cosmos chain.
- **Immutable Past Data**: Once queried, the response can be cached or even persisted for the long term.
- **Rate Limit**: Frequent querying of these blockchain endpoints can lead to throttling and rate limiting of our app.
- **Slow Response**: Some of these endpoints are potentially very slow.

### Database Queries
- **Sequelize ORM**: Sequelize queries and hydrates model objects. It creates a new instance of models per new request from the app.
- **Frequent Find All Queries**: These queries fetch a large amount of data every time they are executed. Consider caching them for less frequently changed data. For example:
```javascript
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
[Cache Patterns - Amazon C

aching Strategies](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- **Cache-Aside (Lazy Loading)**: Read cache if data is hit, otherwise miss.
- **Write-Through**: Update cache on updates.

## Cache Invalidation Techniques
- **TTL Based**: Can be error-prone.
- **Write-Through**: Invalidate related entries on updates to the underlying data.

# Usage

## Config
Caching middleware is enabled by default. Setting `DISABLE_CACHE=TRUE` while deploying your app will disable the caching middleware.

## Route Level Caching Example Usage

**TTL**
- Specify the duration in seconds.
- Return `null` duration to skip caching for a particular request.
- Return `0` duration to cache forever.

**Key**
- The default key for any path is `req.originalUrl`.
- Return `null` key to skip caching for a particular request.

**Namespace: Scope of Caching**
- Key names follow the pattern `<GLOBAL_NAMESPACE>[<USER_NAMESPACE>]route_path_or_someotheridentifier`.
  - Global: Example keys for routes start with `ROUTE_RESPONSE`. If the response is global and the same for all users, use a key like `ROUTE_RESPONSE_/viewGlobalActivity`.
  - User Level: If the query response is user-specific, consider adding user-specific info to the key. Example: `ROUTE_RESPONSE:User<req.user.id>` like `ROUTE_RESPONSE:User1279_viewUserActivity`.

**Key Generator Functions**
Three utility functions are available as samples, and you can also add your own custom function:
- `defaultKeyGenerator`: Good for global routes like `/viewGlobalActivity`. It returns `${req.originalUrl}` as the key, which gets combined with the namespace to generate the full key.
- `defaultUserKeyGenerator`: Use this for user-specific responses. If the user is logged in, the auth middleware will attach the user to the req object. It checks for `req.user` and returns `user:${user.id}_${req.originalUrl}`.
- `lookupKeyDurationInReq`: Use this if you require `req.body` or `req.params` to generate a dynamic key and duration based on the request object. Add your own middleware to generate a custom key and duration and attach it to the request object. This function looks for `req.cacheKey` and `req.cacheDuration` properties attached to the request object by the previous middleware. If either is `null`, it skips caching the response for that particular request.

**Basic Usage**
Add caching as middleware while setting up your route handler. Here, `cacheDecorator.cacheMiddleware(3)` will cache values for 3 seconds.
```javascript
app.get(CACHE_ENDPOINTS.JSON, cacheDecorator.cacheMiddleware(3), async (req, res) => {
  log.info(`${CACHE_ENDPOINTS.JSON} called`);
  res.json({ 'message': 'cachedummy response' });
});
```

**Customize Key & Duration**
Customize the key and duration based on the route body or parameter. Use `lookupKeyDurationInReq` as the key generator and attach `cacheKey` and `cacheDuration` to the request object.
```javascript
app.post(CACHE_ENDPOINTS.CUSTOM_KEY_DURATION, (req, res, next) => {
  log.info(`${CACHE_ENDPOINTS.CUSTOM_KEY_DURATION} called`);
  const body = req.body;
  if (!body || !body.duration || !body.key) {
    return next();
  }
  req.cacheKey = body.key;
  req.cacheDuration = body.duration;
  return next();
}, cacheDecorator.cacheMiddleware(3, lookupKeyDurationInReq), async (req, res) => {
  res.json(req.body);
});


```

**Skip Cache**
Use the `Cache-Control: no-cache` header to skip caching for a particular request. It can provide a quick way to skip caching without changing code. For example, while writing tests, you might want to skip caching by adding this header to all requests from the tests if needed.

## Wrap Functions for Caching

**Scenario 1: Slow Function**
If you have a slow function that is a good candidate for caching or prefetching, consider wrapping the function. The cache wrapping function checks the cache first before re-executing the slow query.
```javascript
const slowGoodCachingCandidateFn = async () => 'new-result';
const key = 'test-key';
const duration = 60;

const wrapFn = cacheDecorator.cacheWrap(
  false,
  slowGoodCachingCandidateFn,
  key,
  duration,
  RedisNamespaces.Function_Response
);
```
The `wrapFn` can be used as a drop-in replacement for the original function.

**Scenario 2: Decompose Function - Slow + Fast**
If you have a function that has both slow parts (cacheable) and fast parts (not cacheable), and the function can easily be broken down into two parts, you can refactor it using cache wrapping.
Example:
```javascript
fn(args) {
  compute_slow_parts_inline
    ...
  compute_fast_parts_inline
    ...
  return {
    slowPartResult,
    fastPartResult
  }
}
```
Refactor the function as follows:
```javascript
compute_slow_parts_fn(args) {
  // function body
}
const wrapFn = cacheDecorator.cacheWrap(...)

fn(args) {
  // Drop-in replacement
  const slowPartResult = wrapFn()
    ...
  compute_fast_parts_inline
    ...
  return {
    slowPartResult,
    fastPartResult
  }
}
```
The dynamic keys and TTL duration can be specified by passing a function as the `key` parameter, which returns either a string or an object with `cacheKey` and `cacheDuration`.

## Background Task Runner - Pre-fetching/Refreshing Results Periodically

**Scenario: Good Candidate to Run in the Background**
- We don't need to compute this for every user.
- The endpoint is not parameterized, so we don't need user input to compute the result.
- Example: Global Activity - can be fetched periodically on schedule to always serve a seemingly fresh result to users.

Using the cache wrap example from above, the first parameter of `cacheWrap` is set to `true` to skip cache lookup and instead override the result in the cache.

**Prepare Function to Run as a Background Task**
Call `cacheWrap` with the first parameter as `true`.
```javascript
const wrapFnOverride = cacheDecorator.cacheWrap(
  true,
  slowGoodCachingCandidateFn,
  key,
  duration,
  RedisNamespaces.Function_Response
);
```

**Start a Background Task**
- It adds the function to run on a fixed interval.
- It also runs the function immediately for the first time.
```javascript
daemon.startTask(
  'myWrapFnLabel',
  async () => await this.wrapFnOverride(...args),
  duration
);
```

**Task Signature**
The daemon can only accept a function with no parameters. The arguments need to be bound in advance. Change your function to the following format, where `..args` are bound from the closure/context where you call `daemon.startTask`.
```javascript
() => wrapOverrideFn(..args)
```

**Daemon Error Handling**
The daemon automatically clears the task in case of failure.

**Re-adding Daemon Task**
Re-adding a task with the same label will cancel the old task and set up a new task with the same label.



**Cancel Task**
A task can be canceled using the same label if needed: `daemon.cancelTask(label)`.

**Constraints**
Running a background task could be resource-intensive. Currently, a background task can be repeated at an allowed interval of 60 seconds or more.

## Activity - Decorator Helper Class
The `Activity` class hides both cache wrapping and the daemon from the user. It declares both `cacheWrap` and `cacheWrapOverride` methods, as well as the `startTask` method by internally calling `daemon.startTask`.

**Sample Usage:**
**Method to Wrap**
```javascript
const getChainStatus = async (models: DB) => {
  // function body
}
```

**Generate Wrapper**
```javascript
export const getChainActivity = new Activity(
  'getChainStatus', // cache label
  getChainStatus, // method to wrap
  'getChainStatus', // cache key
  60 * 5, // 5 minutes TTL
  RedisNamespaces.Global_Response // namespace
);
```

**Drop-In Wrapper**
```javascript
getChainActivity.queryWithCache(models);
```

**Start Daemon Task**
```javascript
getChainActivity.startTask(models);
```
# Performance Benchmarking 

## Key Web Performance Metrics

Analyzing the performance of a website is crucial to ensure efficient functionality and optimal user experience. The three most impactful performance metrics include:

1. **Page Load Time:** Represents the duration for a webpage to fully load. Enhanced user experience and engagement often correlate with quicker page load times.

2. **Time to First Byte (TTFB):** Measures the time from when a user makes an HTTP request to when the first byte of information is received by the client's browser. A shorter TTFB typically indicates efficient server response and network connectivity.

3. **First Contentful Paint (FCP):** Denotes the time from navigation until the first piece of content (text, images, etc.) is rendered on the screen. Lower FCP times can capture user attention quicker and maintain their engagement.

Testing these metrics from varying geographical locations is vital. Website performance can differ significantly based on the user's location due to elements like server location, network latency, and local internet speeds. Assessing performance metrics from different regions globally ensures an all-encompassing understanding of user experiences, aiding in fine-tuning the website for optimal global performance.

## Key Performance Tools

### Browser Network Tab: Chrome/Firefox/Safari

A useful tool for performance analysis, it enables actions like cache disabling, traffic throttling, waterfall graph visualization, request/response analysis, and WebSocket traffic inspection. It also allows exporting of HAR files for future analysis and comparison.

[Chrome DevTools Network Reference Guide](https://developer.chrome.com/docs/devtools/network/reference/)

### Geographical Testing: WebPageTest.org

This tool facilitates performance testing from multiple global locations, providing insights into performance variations based on geography. Key features include HAR file exports, result history storage, result sharing, and verification of CDN setup and caching across various edge servers.

[Example Test Run](https://www.webpagetest.org/result/230620_AiDc78_B3K/)

### Load Testing: Artillery

Load testing evaluates system behavior under specific loads in terms of concurrent users or transactions. It helps identify an application's maximum operating capacity, bottlenecks, and elements causing degradation. 

With Artillery, we can create load tests, like simulating 5 new users every second for 10 seconds:

```yaml
phases:
    - name: "Warm up"
      duration: 10
      arrivalRate: 5
```

Artillery allows defining scenarios for both POST and GET endpoints, capturing responses for use in subsequent requests. It also supports various plugins for metrics export in different formats and direct event sending to Datadog or local statsd servers. 

For a practical implementation, see [this pull request](https://github.com/hicommonwealth/commonwealth/pull/4403). Instructions for running the load tests are as follows:

```bash
git checkout load-testing
yarn --cwd load-testing install
#set up env.sh by copying env.local.sh
yarn test-load
```

### Datadog Dashboards
Two new performance dashboard, that can confirm improvement with regards to latency and call volume overtime.
- They can also help with prioritizing improvements by highlighting call volume and slow endpoints. 
- It helps confirm impact of improvements overtime, shared some examples with corresponding PR eg getAddressProfile larger batches, and performance improvements to some backend api call such as /viewUserActivity and /status.
- Real time metrics reported to Datadog can also highlight unusual spikes in latency and call volume


#### QPS - Query Per Second Dashboard
- It shows QPS per common endpoint
- Here is screenshot from same
<img width="1306" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/c7db4569-65bb-4b09-923c-5a341eb1c38a">

As we notice `getAddressProfile` query reduced from few thousands to few hundreds after recent change on increasing the batch size with this PR https://github.com/hicommonwealth/commonwealth/pull/3391

#### Latency 
- It displays 95th percentile latency for same endpoints as QPS dashboard

- Here is screenshot for same
<img width="1323" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/44116673-4ed8-468d-b9e0-e0cd652ce46b">

As we notice, performance improvements in `viewUserActivity` by 1/3rd as result this PR https://github.com/hicommonwealth/commonwealth/pull/3974, and `status` call by 10x as result of this PR https://github.com/hicommonwealth/commonwealth/pull/3916 & https://github.com/hicommonwealth/commonwealth/pull/4060 - explained in detail [here](https://github.com/hicommonwealth/commonwealth/wiki/request-handler-optimization)
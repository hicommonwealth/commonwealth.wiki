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
We've introduced two new performance dashboards that can help monitor and track improvements regarding latency and call volume over time. 

- These dashboards are instrumental in prioritizing improvements as they bring attention to the call volume and slow endpoints.
- They assist in tracking the impact of improvements over time, illustrated through specific examples corresponding to certain PRs like `getAddressProfile` larger batches and performance enhancements in backend API calls such as `/viewUserActivity` and `/status`.
- Furthermore, they can effectively identify unusual spikes in latency and call volume through real-time metrics reported to Datadog.

#### QPS - Queries Per Second Dashboard

- The dashboard presents the QPS for common endpoints.
- Here's a screenshot for reference:
<img width="1306" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/c7db4569-65bb-4b09-923c-5a341eb1c38a">

From the dashboard, it's clear that the `getAddressProfile` query count has significantly reduced from thousands to mere hundreds after a recent change that increased the batch size. This change can be found in [PR #3391](https://github.com/hicommonwealth/commonwealth/pull/3391)

#### Latency Dashboard 

- The Latency dashboard showcases the 95th percentile latency for the same endpoints as the QPS dashboard.
- Here's a screenshot for your reference:
<img width="1323" alt="image" src="https://github.com/hicommonwealth/commonwealth/assets/4791635/44116673-4ed8-468d-b9e0-e0cd652ce46b">

As observed, significant performance improvements have been achieved in the `viewUserActivity` by a factor of 1/3rd as a result of this [PR #3974](https://github.com/hicommonwealth/commonwealth/pull/3974). 

Similarly, a ten-fold performance increase has been achieved in the `status` call as a result of these PRs: [#3916](https://github.com/hicommonwealth/commonwealth/pull/3916) & [#4060](https://github.com/hicommonwealth/commonwealth/pull/4060). 

These improvements are discussed in detail [here](https://github.com/hicommonwealth/commonwealth/wiki/request-handler-optimization).
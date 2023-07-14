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

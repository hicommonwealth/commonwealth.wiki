# Performance

## Reading Dev Tool Network Tab Numbers in Chrome
[Chrome DevTools Network Tab Reference](https://developer.chrome.com/docs/devtools/network/reference/?utm_source=devtools#timing-explanation)

## Key Ideas:
- Caching
- Database optimization
  - Limiting columns
  - Proper indexing for faster query performance
- Design considerations (both frontend and backend)
  - Limiting data

## Caching

### Considerations
- Invalidation scenarios
- Adhoc TTL/expirations
- Caching common app routes
- Caching common app config and validation data pulled from the database (e.g., validateChain)

## Database Optimization

### Considerations
- Limiting columns pulled from the database (e.g., exclude unnecessary fields like comments body if not required)
- Implementing proper indexing for slow queries
- Redesigning the database schema to enable faster reads, deletes, and updates

## Design
- Redesigning forum pages for improved performance
  - Members
  - Proposals
  - Threads
- Implementing pagination, which requires both frontend and backend changes

### Pagination

#### Pagination Queries
- Pagination by oldest first
- Pagination by newest first
- Pagination by recent activity or other custom metrics

### Considerations
- Limiting data by implementing pagination on commonly accessed pages.
Welcome to the SDC-Project wiki!

# Strategis for scaling servers

## Vertical Scaling

- Increase the capacity of individual servers by upgrading hardware components such as CPU, memory (RAM), storage or network bandwidth
- Vertical scaling may have limitation in terms of scalability and cost-effectiveness, as there's a maximum limit to how much you can upgrade a single server

## Horizontal Scaling

- Add more servers to infrastructure to distribute the workload across multiple machines.
- Implement load balancing mechanisms to evenly distribute incoming requests across the server cluster

## Caching and Content Delivery Networks (CDNs)

- Implement caching mechanisms to store frequently accessed data or static content closer to users, reducing the load on the origin server
- Use CDNs to cache and deliver static assets (such as images, videos, and scripts) from edge servers located closer to end-users, improving performance and reducing latency.

## Database Optimization

- Optimize database queries and indexing to improve database performance and reduce the load on the server.
- Consider database scaling strategies such as sharding, replication, or partitioning to distribute database load across multiple servers.


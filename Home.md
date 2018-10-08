Memcached:
What is Memcached? 
Memcached is

a high-performance and free distributed memory object caching system.
It stores objects as a key value pair similar to hash tables and operates completely as an in-memory data store.
It is probably the second largest used software on the Internet after Linux operating system.

Why Memcached?
Advantages:

It is an extremely light-weight process that can be co-hosted even with application servers.

It reduces database workload and Disk I/O, thereby making it best suited for web/mobile applications

It is technology-agnostic and runs with no or minimal configuration.

Disadvantages:

It has no persistence. Hence, it cannot be used in isolation without a database

It cannot cache large objects > 1MB with key size > 255 characters.

It has co replication. Hence, in case of clustering, the memory stores contain mutually exclusive datasets."

Typical Memcached Deployment Models:

Memcached deployments mostly follow any of the mentioned deployment models:

Co-hosted with Application Server: In this model the Memcached process runs on the same infrastructure like that of the application server.

Central Hosting: In this model, a large server runs the Memcached process which connects with different application server instances through sockets.

The standard port in which Memcached runs is 11211

--------------
Memcached Vs. Redis - Arch Comparison:

![](https://docs-cdn.fresco.me/system/attachments/files/000/195/197/medium/e66d6e704e9a8884dcdb5840b027d5d67327d007/MemcachedVsRedis.jpeg)


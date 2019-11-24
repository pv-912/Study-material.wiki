[a-thorough-introduction-to-distributed-systems BLOG](https://medium.com/free-code-camp/a-thorough-introduction-to-distributed-systems-3b91562c9b3c)

Gather requirements and scope the problem. Ask questions to clarify use cases and constraints. Discuss assumptions.
* Who is going to use it?
* How are they going to use it?
* How many users are there?
* What does the system do?
* What are the inputs and outputs of the system?
* How much data do we expect to handle?
* How many requests per second do we expect?
* What is the expected read to write ratio?
***

![a](https://lethain.com/static/blog/2018/intro-scalable-arch.png)
<br/><br/>
* If you have a **performance** problem, your system is slow for a single user.
* If you have a **scalability** problem, your system is fast for a single user but slow under heavy load
* **Latency** is the time to perform some action or to produce some result.
* **Throughput** is the number of such actions or results per unit of time.
* **Consistency** - Every read receives the most recent write or an error
* **Availability** - Every request receives a response, without the guarantee that it contains the most recent version of the information
* **Partition Tolerance** - The system continues to operate despite arbitrary partitioning due to network failures. 
* **Eventual consistency** makes sure that data of each node of the database gets consistent eventually. Eventual consistency offers low latency at the risk of returning stale(old) data. 
Strong Consistency :  It says data will get passed on to all the replicas as soon as a written request comes to one of the replicas of the database.
But during the time these replicas are being updated with new data, response to any subsequent read/write requests by any of the replicas will get delayed as all replicas are busy in keeping each other consistent.
***
What is a distributed system?
A distributed system in its simplest definition is a group of computers working together as to appear as a single computer to the end-user.
These machines have a shared state, operate concurrently and can fail independently without affecting the whole system’s uptime.

***
On the failure side, an ideal system isn't disrupted by the loss of a server. Losing a server should simply decrease system capacity by the same amount it increased overall capacity when it was added. Let's call this **redundancy**.

* Citrix NetScaler Hardware load balancer.
* HAproxy Software load balancer.

**Redis** is an open-source (BSD licensed), in-memory data structure store, used as a database, cache and message broker.
***
Load balancing helps you scale horizontally across an ever-increasing number of servers, but **caching** will enable you to make vastly better use of the resources you already have, as well as making otherwise unattainable product requirements feasible.
**Caching consists of**: precalculating results (e.g. the number of visits from each referring domain for the previous day), pre-generating expensive indexes (e.g. suggested stories based on a user's click history), and storing copies of frequently accessed data in a faster backend (e.g. Memcache instead of PostgreSQL.
***
**In-memory caches** : The most potent–in terms of raw performance–caches you'll encounter are those which store their entire set of data in memory. Memcached and Redis are both examples of in-memory caches. This is because accesses to RAM are orders of magnitude faster than those to disk.<br/>
On the other hand, you'll generally have far less RAM available than disk space, so you'll need a strategy for only keeping the hot subset of your data in your memory cache. The most straightforward strategy is least recently used and is employed by Memcache. LRU works by evicting less commonly used data in preference of more frequently used data and is almost always an appropriate caching strategy.
***
**CDN** CDNs take the burden of serving static media off of your application servers (which are typically optimized for serving dynamic pages rather than static media) and provide geographic distribution. Overall, your static assets will load more quickly and with less strain on your servers (but a new strain of business expense). <br/>
In a typical CDN setup, a request will first ask your CDN for a piece of static media, the CDN will serve that content if it has it locally available (HTTP headers are used for configuring how the CDN caches a given piece of content). If it isn't available, the CDN will query your servers for the file and then cache it locally and serve it to the requesting user (in this configuration they are acting as a read-through cache).
***

**Cache invalidation**
While caching is fantastic, it does require you to maintain consistency between your caches and the source of truth, at risk of truly bizarre application behavior. Solving this problem is known as cache invalidation. At a high level, the solution is each time a value changes, write the new value into the cache (this is called a write-through cache) or simply delete the current value from the cache and allow a read-through cache to populate it later.

*** 
**Cron** The software utility Cron is a time-based job scheduler in Unix-like computer operating systems. Users that set up and maintain software environments use cron to schedule jobs (commands or shell scripts) to run periodically at fixed times, dates, or intervals. It typically automates system maintenance or administration—though its general-purpose nature makes it useful for things like downloading files from the Internet and downloading email at regular intervals.

***
**Platform layer**
Most applications start out with a web application communicating directly with a database. This approach tends to be sufficient for most applications, but there are some compelling reasons for adding a platform layer, such that your web applications communicate with a platform layer which in turn communicates with your databases.<br/>
* First, separating the platform and web application allow you to scale the pieces independently. If you add a new API, you can add platform servers without adding unnecessary capacity for your web application tier.<br/>
* Second, adding a platform layer can be a way to reuse your infrastructure for multiple products or interfaces (a web application, an API, an iPhone app, etc) without writing too much redundant boilerplate code for dealing with caches, databases, etc.<br/>
* Third, a sometimes underappreciated aspect of platform layers is that they make it easier to scale an organization. At their best, a platform exposes a crisp product-agnostic interface that masks implementation details. If done well, this allows multiple independent teams to develop utilizing the platform's capabilities, as well as another team implementing/optimizing the platform itself.
![a](https://lethain.com/static/blog/intro_arch/platform_layer.png)
***
**MapReduce** is a programming model and an associated implementation for processing and generating big data sets with a parallel, distributed algorithm on a cluster.<br/>
A MapReduce program is composed of a mapping procedure, which performs filtering and sorting (such as sorting students by the first name into queues, one queue for each name), and a reduce method, which performs a summary operation (such as counting the number of students in each queue, yielding name frequencies). The "MapReduce System" (also called "infrastructure" or "framework") orchestrates the processing by marshaling the distributed servers, running the various tasks in parallel, managing all communications and data transfers between the various parts of the system, and providing for redundancy and fault tolerance.
***

The **Apache Hadoop** software library is a framework that allows for the distributed processing of large data sets across clusters of computers using simple programming models. It is designed to scale up from single servers to thousands of machines, each offering local computation and storage. Rather than rely on hardware to deliver high-availability, the library itself is designed to detect and handle failures at the application layer, so delivering a highly-available service on top of a cluster of computers, each of which may be prone to failures.


**Apache HBase** is the Hadoop database, a distributed, scalable, big data store.
Use Apache HBase when you need random, realtime read/write access to your Big Data. This project's goal is the hosting of very large tables -- billions of rows X millions of columns -- atop clusters of commodity hardware. Apache HBase is an open-source, distributed, versioned, non-relational database modeled 


The **Apache Hive** data warehouse software facilitates reading, writing, and managing large datasets residing in distributed storage using SQL. The structure can be projected onto data already in storage. A command-line tool and JDBC driver are provided to connect users to Hive.
***
**Reverse Proxy**
A reverse proxy, like varnish, centralizes internal services and provides unified interfaces to the public. For example, www.example.com/index and www.example.com/sports appear to come from the same domain, but in fact, they are from different microservices behind the reverse proxy. The reverse proxy could also help with caching and load balancing.


**Stateless**  : The server would not store any state, that is session information to identify the user over multiple subsequent requests. Each request should include some way of identifying the user. One way to achieve that is to use a token (for example JSON web token or oAuth). This token would be sent with each request (usually in the request headers).

**_Fault Tolerance_** — a cluster of ten machines across two data centers is inherently more fault-tolerant than a single machine. Even if one data center catches on fire, your application would still work.

**Low Latency** — The time for a network packet to travel the world is physically bounded by the speed of light. For example, the shortest possible time for a request‘s round-trip time (that is, go back and forth) in a fiber-optic cable between New York to Sydney is 160ms. Distributed systems allow you to have a node in both cities, allowing traffic to hit the node that is closest to it.

Most distributed databases are NoSQL non-relational databases, limited to key-value semantics. They provide incredible performance and scalability at **the cost of consistency or availability**.

***

**CAP Theorem** 

![cap](https://miro.medium.com/max/819/1*hIUyhmHbihiiMRP7hWgBSw.png)

the CAP theorem states that a distributed data store cannot simultaneously be consistent, available and partition tolerant.

Examples of eventual consistency database with the available distributed system — Cassandra, Riak, Voldemort
Of course, there are other data stores which prefer stronger consistency — HBase, Couchbase, Redis, Zookeeper

**Cassandra** , is a distributed No-SQL database which prefers the AP properties out of the CAP, settling with eventual consistency. I must admit this may be a bit misleading, as Cassandra is highly configurable — you can make it provide strong consistency at the expense of availability as well, but that is not its common use case.

Cassandra uses consistent hashing to determine which nodes out of your cluster must manage the data you are passing in. You set a replication factor, which basically states how many nodes you want to replicate your data.


Also, in such data stores, deletes don’t get applied instantly, data is retained for certain days (to support undeleting) before getting removed from the system permanently.

Cassandra addresses the problem of failures by employing a peer-to-peer distributed system across homogeneous nodes where data is distributed among all nodes in the cluster. Each node frequently exchanges state information about itself and other nodes across the cluster using peer-to-peer gossip communication protocol. A sequentially written commit log on each node captures write activity to ensure data durability. 
Cassandra does not provide some fundamental features of ACID databases — namely, transactions.

***

**Consensus** Database transactions are tricky to implement in distributed systems as they require each node to agree on the right action to take (abort or commit). This is known as consensus and it is a fundamental problem in distributed systems.

***
Distributed computing is the key to the influx of Big Data processing.  It is the technique of splitting an enormous task (e.g aggregate 100 billion records), of which no single computer is capable of practically executing on its own, into many smaller tasks, each of which can fit into a single commodity machine. 

**MapReduce** can be simply defined as two steps — mapping the data and reducing it to something meaningful.
MapReduce is somewhat legacy nowadays and brings some problems with it. Because it works in batches (jobs) a problem arises where if your job fails — you need to restart the whole thing. Namely Lambda Architecture (mix of batch processing and stream processing) and Kappa Architecture (only stream processing). These advances in the field have brought new tools enabling them — Kafka Streams, Apache Spark, Apache Storm, Apache Samza.

**HDFS** HDFS
Hadoop Distributed File System (HDFS) is the distributed file system used for distributed computing via the Hadoop framework. Boasting widespread adoption, it is used to store and replicate large files (GB or TB in size) across many machines.
Its architecture consists mainly of NameNodes and DataNodes. NameNodes are responsible for keeping metadata about the cluster, like which node contains which file blocks. They act as coordinators for the network by figuring out where best to store and replicate files, tracking the system’s health. DataNodes simply store files and execute commands like replicating a file, writing a new one and others.
***
**Distributed Messaging**

**RabbitMQ** — Message broker which allows you finer-grained control of message trajectories via routing rules and other easily configurable settings. It can be called a smart broker, as it has a lot of logic in it and tightly keeps track of messages that pass through it. Provides settings for both AP and CP from CAP. Uses a push model for notifying the consumers.

**Kafka** — Message broker (and all-out platform) which is a bit lower level, as in it does not keep track of which messages have been read and does not allow for the complex routing logic. This helps it achieve amazing performance. 

***

**Erlang Virtual Machine**
Erlang is a functional language that has great semantics for concurrency, distribution, and fault-tolerance. 
Its model works by having many isolated lightweight processes all with the ability to talk to each other via a built-in system of message passing. 

**BitTorrent**
BitTorrent is one of the most widely used protocol for transferring large files across the web via torrents. The main idea is to facilitate file transfer between different peers in the network without having to go through the main server.
Using a BitTorrent client, you connect to multiple computers across the world to download a file. When you open a .torrent file, you connect to a so-called tracker, which is a machine that acts as a coordinator. It helps with peer discovery, showing you the nodes in the network which have the file you want.

***
[Kafka BLog](https://hackernoon.com/thorough-introduction-to-apache-kafka-6fbf2989bbc1)
**Kafka**  allowing you to redundantly store absurd amounts of data, have a message bus with huge throughput (millions/sec) and use real-time stream processing on the data that goes through it all at once.
Kafka is distributed in the sense that it stores, receives and sends messages on different nodes (called brokers).

**Commit Log** A commit log (also referred to as write-ahead log, transaction log) is a persistent ordered data structure which only supports appends. You cannot modify nor delete records from it. It is read from left to right and guarantees item ordering.

Kafka actually stores all of its messages to disk (more on that later) and having them ordered in the structure lets it take advantage of sequential disk reads.

* Reads and writes are a constant time O(1) (knowing the record ID), which compared to other structure’s O(log N) operations on disk is a huge advantage, as each disk seek is expensive.
* Reads and writes do not affect another. Writing would not lock reading and vice-versa

The reason Kafka has grown in popularity (and continues to do so) is one key thing — businesses nowadays benefit greatly from event-driven architecture. 

**What is Zookeeper?** Zookeeper is a distributed key-value store. It is highly-optimized for reads but writes are slower. It is most commonly used to store metadata and handle the mechanics of clustering (heartbeats, distributing updates/configurations, etc).

It allows clients of the service (the Kafka brokers) to subscribe and have changes sent to them once they happen. This is how brokers know when to switch partition leaders. Zookeeper is also extremely fault-tolerant and it ought to be, as Kafka heavily depends on it.


***
Event-driven: An event, representing something that has happened to which other components may react, should generally be distributed widely. The service raising the event doesn’t know its consumers – it simply makes the event available. It doesn’t expect a confirmation from anyone that the event has been “handled”.

Event-driven architectures are loosely coupled architectures where programming logic is centered around the production, detection, and consumption of events. Besides this general principle, event-driven architectures don't specify too much detail. All of the following could be considered event-driven architectures:
* A chip programmed using some HDL (Hardware Description Language).
* An event loop that accepts connections, reads data, processes data and writes data.
* A front end program was written to handle user and network events using the callback mechanism.

 event-driven architectures are "don't call us, we'll call you" where polling is "keep calling us". It is about mentality/context first, non-functionals later.

Disadvantage :  
* Coupling Event:based system couples the client and the server together (the client knows the server and the server knows the client), which makes scaling harder.
* Cost: Event-based architecture is more performant by holding onto more resources (data structures that maps to the client), and hence isn't as resource-efficient.
* Complexity: Event-based architecture will need to deal with fault tolerance on both sides (client needs to address server failing; server needs to handle client failing).
1. Creation of events is often costly
2. Event-Driven systems usually assume 2-way communication
3. Keeping a connection alive all the time is costly and impossible in some circumstances.
4. Event-Driven architectures assume that clients are ready to receive the event all the time.
5. Event-Driven architectures are often complex to implement, understand and maintain. Event-driven is multithreaded and asynchronous by nature, where both multiplies complexity polynomially.  

***
**Load sharing** is the per packet or per destination based mechanism where one packet goes via one link and the other goes via another.

A **message queue** is a software engineering component used for communication between processes or between threads within the same process. Message queues provide an asynchronous communication protocol in which the sender and receiver of messages don't need to interact at the same time - messages are held in the queue until the recipient retrieves them. <br/>
Message queues are used within operating systems or applications as a way for programs to communicate with one another. They may also be used to pass messages between computer systems.
Message queues
Message queues receive, hold, and deliver messages. If an operation is too slow to perform inline, you can use a message queue with the following workflow:

An application publishes a job to the queue, then notifies the user of job status
A worker picks up the job from the queue, processes it, then signals the job is complete
The user is not blocked and the job is processed in the background. During this time, the client might optionally do a small amount of processing to make it seem like the task has completed. For example, if posting a tweet, the tweet could be instantly posted to your timeline, but it could take some time before your tweet is actually delivered to all of your followers.

If queues start to grow significantly, the queue size can become larger than memory, resulting in cache misses, disk reads, and even slower performance. Back pressure can help by limiting the queue size, thereby maintaining a high throughput rate and good response times for jobs already in the queue. Once the queue fills up, clients get a server busy or HTTP 503 status code to try again later. Clients can retry the request at a later time,

We can introduce a cache for metadata servers to cache hot database rows. We can use Memcache to cache the data and Application servers before hitting the database can quickly check if the cache has desired rows. Least Recently Used (LRU) can be a reasonable cache eviction policy for our system.
***
**Server-Sent Events (SSEs)**
Under SSEs the client establishes a persistent and long-term connection with the server. The server uses this connection to send data to a client. If the client wants to send data to the server, it would require the use of another technology/protocol to do so.

* Client requests data from a server using regular HTTP.
* The requested webpage opens a connection to the server.
* The server sends the data to the client whenever there’s new information available.
* SSEs are best when we need real-time traffic from the server to the client or if the server is generating data in a loop and will be sending multiple events to the client.

***
**Wide column store**
A wide column store's basic unit of data is a column (name/value pair). A column can be grouped in column families (analogous to a SQL table). Super column families further group column families. You can access each column independently with a row key, and columns with the same row key form a row. Each value contains a timestamp for versioning and for conflict resolution.

***
**Hypertext transfer protocol (HTTP)**
HTTP is a method for encoding and transporting data between a client and a server. It is a request/response protocol: clients issue requests and servers issue responses with relevant content and completion status info about the request. HTTP is self-contained, allowing requests and responses to flow through many intermediate routers and servers that perform load balancing, caching, encryption, and compression.

**TCP** is a connection-oriented protocol over an IP network. Connection is established and terminated using a handshake. All packets sent are guaranteed to reach the destination in the original order and without corruption through:

Sequence numbers and checksum fields for each packet
Acknowledgement packets and automatic retransmission
If the sender does not receive a correct response, it will resend the packets. If there are multiple timeouts, the connection is dropped. TCP also implements flow control and congestion control. These guarantees cause delays and generally result in less efficient transmission than UDP.

**UDP** is connectionless. Datagrams (analogous to packets) are guaranteed only at the datagram level. Datagrams might reach their destination out of order or not at all. UDP does not support congestion control. Without the guarantees that TCP support, UDP is generally more efficient.

UDP can broadcast, sending datagrams to all devices on the subnet. This is useful with DHCP because the client has not yet received an IP address, thus preventing a way for TCP to stream without the IP address.

***
**Remote procedure call (RPC)**
In an RPC, a client causes a procedure to execute on a different address space, usually a remote server. The procedure is coded as if it were a local procedure call, abstracting away the details of how to communicate with the server from the client program. Remote calls are usually slower and less reliable than local calls so it is helpful to distinguish RPC calls from local calls.
***
**Representational state transfer (REST)**
REST is an architectural style enforcing a client/server model where the client acts on a set of resources managed by the server. The server provides a representation of resources and actions that can either manipulate or get a new representation of resources. All communication must be stateless and cacheable.

There are four qualities of a RESTful interface:

* Identify resources (URI in HTTP) - use the same URI regardless of any operation.
* Change with representations (Verbs in HTTP) - use verbs, headers, and body.
* Self-descriptive error message (status response in HTTP) - Use status codes, don't reinvent the wheel.
* HATEOAS (HTML interface for HTTP) - your web service should be fully accessible in a browser.

DISADVANTAGE
* REST is focused on exposing data. It minimizes the coupling between client/server and is often used for public HTTP APIs. REST uses a more generic and uniform method of exposing resources through URIs, representation through headers, and actions through verbs such as GET, POST, PUT, DELETE, and PATCH. Being stateless, REST is great for horizontal scaling and partitioning.
* REST typically relies on a few verbs (GET, POST, PUT, DELETE, and PATCH) which sometimes doesn't fit your use case. For example, moving expired documents to the archive folder might not cleanly fit within these verbs.
* Fetching complicated resources with nested hierarchies requires multiple round trips between the client and server to render single views, e.g. fetching content of a blog entry and the comments on that entry. For mobile applications operating in variable network conditions, these multiple roundtrips are highly undesirable.
* Over time, more fields might be added to an API response and older clients will receive all new data fields, even those that they do not need, as a result, it bloats the payload size and leads to larger latencies.
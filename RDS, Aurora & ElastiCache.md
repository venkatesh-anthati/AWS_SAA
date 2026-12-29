# RDS, Aurora & ElastiCache – Database Services

# 1. Amazon RDS Overview

## 1.1 What is Amazon RDS?

RDS stands for **Relational Database Service**.

- It is a managed database service for databases that use SQL as a query language.
- It allows us to create databases in the cloud that are managed by AWS.

### Supported Database Engines

Amazon RDS supports the following database engines:

- PostgreSQL.
- MySQL.
- MariaDB.
- Oracle.
- Microsoft SQL Server.
- IBM Db2.
- Amazon Aurora (AWS proprietary database technology).

## 1.2 Advantages of Using RDS Instead of Deploying a Database on EC2

RDS is a managed service, which means AWS takes care of many database administration activities.

### Main Advantages

- **Automated provisioning:** AWS handles database provisioning.
- **OS patching:** AWS manages the underlying operating system maintenance.
- **Automated backups:** Continuous backups and the ability to restore the database to a specific point in time (Point-in-Time Recovery).
- **Monitoring dashboards:** Provides monitoring capabilities.
- **Read Replicas:** Helps improve read performance.
- **Multi-AZ setup:** Provides high availability and disaster recovery.
- **Maintenance windows:** Allows scheduled maintenance and upgrades.
- **Scaling:** Supports vertical and horizontal scaling options.
- **Storage:** Database storage is backed by Amazon EBS.

### Important Point

We cannot SSH into standard Amazon RDS database instances because AWS manages the underlying infrastructure.

---

# 2. RDS Storage Auto Scaling

## 2.1 What is Storage Auto Scaling?

Storage Auto Scaling helps increase the storage capacity of an RDS database instance dynamically.

When RDS detects that the database is running out of free storage, it can automatically increase the allocated storage.

This helps us avoid manually modifying the database storage whenever it becomes full.

## 2.2 How Does It Work?

To enable Storage Auto Scaling, we need to configure a **Maximum Storage Threshold**.

This is the maximum storage limit up to which RDS can automatically increase the database storage.

### Storage Auto Scaling Conditions

RDS automatically modifies the storage when:

- Free storage is less than 10% of the allocated storage.
- The low-storage condition lasts for at least 5 minutes.
- At least 6 hours have passed since the last storage modification, or the storage optimization period has completed, whichever is longer.

### Key Points

- Helps avoid manual storage scaling.
- Useful for applications with unpredictable workloads.
- Supports RDS database engines that offer Storage Auto Scaling.

---

# 3. RDS Read Replicas – Read Scalability

## 3.1 What are RDS Read Replicas?

Read Replicas are copies of the primary database that are used to handle read requests.

They help improve the read performance of a database by distributing read workloads across additional database instances.

### Example from My Current Project

Read Replicas are similar to having a copy of the production database that is used only for reading data, such as running `SELECT` queries.

In our current project, we have `pdb_mirror`, which can be understood as a similar concept.

## 3.2 Key Features of Read Replicas

- An RDS database can have up to 15 Read Replicas, depending on the database engine.
- Read Replicas can be created:
  - Within the same Availability Zone.
  - Across different Availability Zones.
  - Across different AWS Regions.
- Replication is asynchronous.
- Because replication is asynchronous, the data in a Read Replica may not be immediately up to date with the primary database. This is called eventual consistency.
- Read Replicas can be promoted to become independent databases.
- Applications must update their database connection strings to use the Read Replicas.

## 3.3 RDS Read Replicas – Use Cases

Consider the following scenario:

- You have a production database handling the normal application workload.
- You want to run a reporting application to perform analytics.
- Instead of running reporting queries on the production database, you create a Read Replica.
- The reporting application uses the Read Replica.
- The production application is not affected by the additional reporting workload on the primary database.

### Important Point

Read Replicas are generally used for read-only workloads, such as:

- `SELECT`

They are not intended for directly executing write operations such as:

- `INSERT`
- `UPDATE`
- `DELETE`

## 3.4 RDS Read Replicas – Network Cost

In AWS, data transfer between Availability Zones can have network costs.

However, for RDS Read Replicas within the same AWS Region, the usual inter-AZ data transfer charge for replication does not apply.

---

# 4. RDS Multi-AZ – Disaster Recovery

## 4.1 What is RDS Multi-AZ?

RDS Multi-AZ provides high availability by maintaining a primary database and a standby database in another Availability Zone.

### How Does It Work?

- The primary database handles the application's read and write operations.
- The standby database is maintained for failover.
- The standby database is not used to handle normal read or write requests.
- If the primary database fails, RDS automatically fails over to the standby database.
- The standby database becomes the new primary database.

### Important Point

A standard Multi-AZ standby database is used for failover, not for read scaling.

If we need to improve read performance, we should use Read Replicas.

A Read Replica can also be configured with Multi-AZ for additional availability.

## 4.2 Practical Demonstration – Create a Read Replica

To create a Read Replica:

1. Go to **Amazon RDS → Databases**.
2. Select the database that you have already created.
3. Click **Actions**.
4. Select **Create Read Replica**.
5. Configure the required settings.
6. Create the Read Replica.

## 4.3 Practical Demonstration – Delete an RDS Database

To delete an RDS database:

1. Go to **Amazon RDS → Databases**.
2. Select the database.
3. Choose the delete option.
4. Review the deletion settings.
5. Configure the final snapshot and deletion protection options as required.
6. Confirm the deletion.

**Note:** If you want to delete a database, deletion protection must be disabled first. Be careful when deciding whether to create a final snapshot, because it may be required to recover the database later.

---

# 5. RDS – From Single-AZ to Multi-AZ

## 5.1 How to Convert a Single-AZ Database to Multi-AZ

We can convert an existing Single-AZ RDS database to Multi-AZ without manually stopping the database.

### Steps

1. Go to **Amazon RDS → Databases**.
2. Select the database.
3. Click **Modify**.
4. Enable the Multi-AZ configuration.
5. Apply the changes.

## 5.2 What Happens Behind the Scenes?

When we modify a Single-AZ database to Multi-AZ, AWS performs the following operations:

1. A snapshot is taken of the primary database.
2. A new database is restored from that snapshot in another Availability Zone.
3. The new database becomes the standby database.
4. Synchronous replication is established between the primary and standby databases.

This allows RDS to maintain a standby database for failover.

---

# 6. RDS Custom

## 6.1 What is RDS Custom?

RDS Custom is a managed database service that provides access to the underlying operating system and database environment for supported database engines.

It is useful when we need more administrative control over the database and operating system.

RDS Custom supports:

- Oracle.
- Microsoft SQL Server.

## 6.2 What Can We Do with RDS Custom?

With RDS Custom, we can:

- Configure database settings.
- Install patches.
- Customize the underlying operating system.
- Access the underlying EC2 instance using SSH or SSM Session Manager.
- Perform certain operating system and database-level customizations.

### Automation Mode

We can deactivate Automation Mode when we need to perform certain customizations.

It is better to take a database snapshot before performing customizations.

There is a possibility that a customization may cause problems with the database environment.

## 6.3 RDS vs RDS Custom

| Feature | RDS | RDS Custom |
|---|---|---|
| OS Management | Managed by AWS | Provides access for customization |
| Database Management | Managed by AWS | Provides additional administrative control |
| OS Access | No direct SSH access | SSH or SSM access is supported |
| Customization | Limited | More customization options |
| Use Case | Standard managed database requirements | Applications requiring OS or database customization |

---

# 7. Amazon Aurora

## 7.1 What is Amazon Aurora?

Amazon Aurora is a proprietary database technology developed by AWS. It is not open source.

Aurora supports:

- MySQL compatibility.
- PostgreSQL compatibility.

This means that applications using MySQL or PostgreSQL drivers can work with the corresponding Aurora-compatible database.

## 7.2 Key Features of Aurora

- Aurora storage automatically grows in increments of 10 GB, up to 256 TB.
- Aurora can have up to 15 Read Replicas.
- Replication is faster than traditional MySQL replication, with replica lag typically below 10 milliseconds.
- Aurora provides high availability as part of its architecture.
- Aurora supports automatic failover.

---

# 8. Aurora Replicas – Auto Scaling

Aurora supports Auto Scaling for Read Replicas.

## 8.1 How Does It Work?

When there are many read requests from clients, additional Aurora Read Replicas can be created using Auto Scaling.

### Example

- Multiple clients are sending read requests to the database.
- The existing Read Replicas are handling the incoming traffic.
- If the workload increases, Aurora Auto Scaling can add more Read Replicas.
- The Reader Endpoint distributes connections across the available replicas.
- The additional replicas help handle the increased read workload and reduce the load on individual instances.
- When the workload decreases, Auto Scaling can reduce the number of replicas.

This helps Aurora handle changing read workloads automatically.

---

# 9. Aurora High Availability and Read Scaling

## 9.1 Aurora Endpoints

Aurora provides different endpoints for connecting to the database.

### 1. Writer Endpoint

- The Writer Endpoint points to the primary database instance.
- Applications use this endpoint for write operations.
- It can also handle read operations.

### 2. Reader Endpoint

- The Reader Endpoint is used to connect to Aurora Read Replicas.
- It provides connection-level load balancing across the available Read Replicas.
- When additional Read Replicas are added through Auto Scaling, the Reader Endpoint can distribute new connections across them.

### 3. Custom Endpoint

Custom Endpoints allow us to connect to a selected group of Aurora database instances.

They are useful when we have different types or sizes of database instances and want specific workloads to use particular instances.

## 9.2 Aurora Storage and High Availability

Aurora maintains six copies of data across three Availability Zones.

### Key Points

- Six copies of data are maintained across three AZs.
- Four out of six copies are required for write operations.
- Three out of six copies are required for read operations.
- Aurora uses peer-to-peer replication for self-healing.
- Storage is distributed across hundreds of volumes.
- One Aurora instance handles write operations as the primary instance.
- Automated failover for the primary instance can happen in less than 30 seconds.
- The primary instance can have up to 15 Aurora Read Replicas.
- Cross-Region Replication is supported.

---

# 10. Aurora Advanced Concepts – Custom Endpoints

## 10.1 Why Do We Need Custom Endpoints?

We can have different types and sizes of Aurora database instances within the same Aurora cluster.

For example:

- Some instances may be `db.r3.large`.
- Other instances may be `db.r5.2xlarge`.

The larger instances have more processing capacity and can be useful for workloads that require more resources, such as analytics.

If we want specific workloads to use the more powerful instances, we can create Custom Endpoints.

## 10.2 Example

Suppose we have:

- Smaller Aurora instances handling normal read workloads.
- Larger Aurora instances handling heavy analytical queries.

We can create a Custom Endpoint that includes the larger instances.

The application performing analytical queries can connect through this Custom Endpoint.

This helps us direct specific workloads to the appropriate database instances.

### Important Point

When Custom Endpoints are configured, the default Reader Endpoint does not disappear.

We can continue using the Reader Endpoint when required, but we can use Custom Endpoints for workloads that need a specific group of instances.

---

# 11. Aurora Serverless

## 11.1 What is Aurora Serverless?

Aurora Serverless is an automated database configuration that automatically adjusts database capacity based on actual usage.

It is useful when we do not know whether the workload will be high or low, or when the workload is unpredictable.

## 11.2 Key Features

- Automated database capacity management.
- Automatically scales based on actual usage.
- Useful for infrequent workloads.
- Useful for intermittent workloads.
- Useful for unpredictable workloads.
- No need for traditional capacity planning.
- Pay based on usage, which can be more cost-effective for suitable workloads.

---

# 12. Aurora Global Database – Cross-Region Replication

## 12.1 What is Aurora Global Database?

Aurora Global Database allows us to replicate database data across multiple AWS Regions.

It is useful for:

- Disaster Recovery.
- Reducing read latency for applications in different Regions.
- Supporting applications that operate across geographical locations.

## 12.2 Key Features

- One primary Region supports read and write operations.
- Up to 10 secondary Regions can be configured as read-only Regions.
- Replication lag is typically less than one second.
- Each secondary Region can have up to 16 Read Replicas.
- Helps reduce read latency for applications in different Regions.
- Promoting another Region for disaster recovery can have an RTO of less than one minute.

### Important Point

Aurora Global Database is a recommended option for cross-Region database requirements when low replication lag and disaster recovery are important.

---

# 13. Babelfish for Aurora PostgreSQL

## 13.1 What is Babelfish?

Babelfish for Aurora PostgreSQL allows Aurora PostgreSQL to understand commands that are intended for Microsoft SQL Server, such as T-SQL.

It helps migrate applications that were originally built using Microsoft SQL Server to Aurora PostgreSQL with little or no code changes in suitable cases.

## 13.2 Why Do We Need Babelfish?

Consider an application that uses Microsoft SQL Server.

- The application uses T-SQL commands.
- The application connects using the Microsoft SQL Server client driver.
- PostgreSQL uses PostgreSQL-compatible SQL syntax and drivers.

If we migrate the database to PostgreSQL, we may otherwise need to modify the application code and database queries.

Babelfish helps avoid much of this work by allowing Aurora PostgreSQL to understand SQL Server-compatible commands.

## 13.3 Key Features

- Allows Aurora PostgreSQL to understand commands targeted at Microsoft SQL Server, such as T-SQL.
- Helps Microsoft SQL Server-based applications work with Aurora PostgreSQL.
- Requires little or no code changes for supported application features.
- Allows applications to continue using the Microsoft SQL Server client driver.
- Can be used as part of a database migration using AWS Schema Conversion Tool (SCT) and AWS Database Migration Service (DMS).

---

# 14. RDS & Aurora Backups

Amazon RDS and Aurora provide automated backups and manual database snapshots.

## 14.1 Automated Backups

Automated backups help us recover a database to a specific point in time.

### Key Points

- RDS performs automated database backups during the configured backup window.
- Transaction logs are backed up regularly.
- This provides the ability to restore the database to a point in time.
- Automated backup retention can be configured from 1 to 35 days.
- Setting the retention period to 0 disables automated backups for RDS.

## 14.2 Manual DB Snapshots

Manual database snapshots are created by the user.

### Key Points

- They are manually triggered by the user.
- They can be retained for as long as required.
- They are useful when we want to preserve a database at a particular point in time.

## 14.3 Important Point – Stopped RDS Databases

Even when an RDS database is stopped, we continue to pay for its allocated storage.

If we plan to keep a database stopped for a long time, we can consider taking a snapshot and restoring the database when required.

---

# 15. Aurora Database Cloning

## 15.1 What is Aurora Database Cloning?

Aurora Database Cloning allows us to create a new Aurora DB Cluster from an existing Aurora DB Cluster.

It is faster than the traditional snapshot-and-restore process.

## 15.2 How Does It Work?

Aurora cloning uses a **Copy-on-Write** protocol.

### Steps Behind the Scenes

1. A new database cluster is created from an existing database cluster.
2. Initially, both clusters use the same underlying data volume.
3. No complete copy of the data is required at the beginning.
4. When changes are made to the new database cluster, additional storage is allocated.
5. The modified data is copied and separated from the original data.

## 15.3 Advantages

- Very fast.
- Cost-effective.
- Avoids copying the entire database at the beginning.
- Useful for creating a staging database from a production database.
- Allows testing and development without directly impacting the production database.

---

# 16. RDS & Aurora Security

RDS and Aurora provide different security features to protect database access and data.

## 16.1 Encryption at Rest

- Database storage and Read Replicas can be encrypted using AWS KMS.
- Encryption must be configured when creating the database.
- If the primary database is not encrypted, its Read Replicas cannot simply be configured as encrypted.
- To encrypt an existing unencrypted database, take a database snapshot and restore it with encryption enabled.

## 16.2 Encryption in Transit

- RDS and Aurora support TLS encryption for connections.
- Applications can use AWS-provided TLS root certificates on the client side to establish secure connections.

## 16.3 IAM Authentication

IAM Database Authentication allows applications to authenticate with supported database engines using IAM credentials instead of relying only on traditional database usernames and passwords.

## 16.4 Security Groups

Security Groups control network access to RDS and Aurora databases.

They determine which resources can connect to the database.

## 16.5 SSH Access

- Standard RDS and Aurora databases do not provide SSH access to the underlying operating system.
- RDS Custom provides access to the underlying environment through SSH or SSM, subject to its configuration.

## 16.6 Audit Logs

Audit logs can be enabled and sent to CloudWatch Logs for monitoring and longer-term retention.

---

# 17. Amazon RDS Proxy

## 17.1 What is RDS Proxy?

Amazon RDS Proxy helps improve database efficiency by managing and pooling database connections.

It reduces stress on database resources such as CPU and RAM and helps minimize the number of open database connections and connection timeouts.

## 17.2 Why Do We Need RDS Proxy?

Consider a situation where multiple application requests are sent to the database at the same time.

If every request creates a separate database connection, the database may become overloaded because of too many open connections.

RDS Proxy helps manage and reuse database connections to reduce this problem.

### Example – AWS Lambda

Suppose we have multiple AWS Lambda functions that need to connect to the database based on a schedule.

If many Lambda functions send requests to the database simultaneously, they can create a large number of database connections.

To reduce this connection pressure, we can use RDS Proxy.

## 17.3 Key Features

- Improves database efficiency.
- Reduces stress on database resources such as CPU and RAM.
- Minimizes open database connections.
- Helps reduce connection timeouts.
- Serverless and automatically scales.
- Highly available and supports Multi-AZ.
- Can reduce RDS and Aurora failover time by up to 66%.
- Supports RDS engines such as:
  - MySQL.
  - PostgreSQL.
  - MariaDB.
  - Microsoft SQL Server.
- Supports Aurora:
  - MySQL.
  - PostgreSQL.
- Requires no code changes for most applications.
- Can enforce IAM Authentication.
- Can securely store database credentials in AWS Secrets Manager.

### Important Point

RDS Proxy is never publicly accessible. It must be accessed from within the VPC.

---

# 18. Amazon ElastiCache Overview

## 18.1 What is Amazon ElastiCache?

Amazon ElastiCache is a managed in-memory caching service.

Just as RDS provides managed relational databases, ElastiCache provides managed Redis and Memcached caching capabilities.

Caches are in-memory data stores that provide:

- High performance.
- Low latency.
- Faster data access.

## 18.2 Why Do We Need ElastiCache?

ElastiCache helps reduce the workload on databases, especially for applications that frequently read the same data.

### Example – Database Caching

Consider a user requesting some data from the database.

The application first checks whether the requested data is available in ElastiCache.

**Cache Hit:**

- If the requested data is already available in the cache, it is returned to the user.
- The application does not need to fetch the same data from the database again.
- This reduces latency and database workload.

**Cache Miss:**

- If the requested data is not available in the cache, the application fetches it from the database.
- The application can then store the retrieved data in ElastiCache.
- If another user requests the same data later, the application can retrieve it from the cache.

### TTL – Time to Live

We can configure a TTL (Time to Live) for cached data.

TTL determines how long data remains in the cache before it expires.

## 18.3 Key Features of ElastiCache

- Managed Redis and Memcached services.
- In-memory data storage.
- High performance and low latency.
- Helps reduce database load for read-intensive workloads.
- Helps make applications stateless.
- AWS manages OS maintenance and patching, optimizations, setup, configuration, monitoring, failure recovery and backups, depending on the engine and deployment configuration.

### Important Point

Using ElastiCache generally requires application code changes so that the application can read from and write to the cache.

---

# 19. ElastiCache Use Cases

## 19.1 Database Cache

ElastiCache can be used as a database cache.

It stores frequently accessed data so that applications do not need to repeatedly fetch the same data from the database.

## 19.2 User Session Store

ElastiCache can also be used to store temporary user session information.

### Example

1. A user logs in using their credentials.
2. The application stores the user's session data in ElastiCache.
3. When the user accesses another application instance, the application retrieves the session information from ElastiCache.
4. The user does not need to log in again just because the request is handled by a different instance.

This helps make the application stateless because session information is maintained outside the individual application instances.

---

# 20. ElastiCache Authentication

ElastiCache supports different authentication mechanisms depending on the engine.

### Redis

- Supports Redis authentication.
- Supports IAM Authentication for supported Redis configurations.

### Memcached

- Supports SASL-based authentication.

---

# 21. ElastiCache Caching Patterns

There are different caching patterns that applications can use.

## 21.1 Lazy Loading

- Data is loaded into the cache only when it is requested.
- When an application requests data, it first checks the cache.
- If the data is not available, it fetches the data from the database and stores it in the cache.

## 21.2 Write-Through

- Data is added to or updated in the cache whenever it is written to the database.
- This helps keep the cache updated when database changes occur.

## 21.3 Session Store

- Stores temporary user session data.
- Helps applications retrieve session information across different application instances.

---

# 22. ElastiCache – Redis vs Memcached

| Feature | Redis | Memcached |
|---|---|---|
| Multi-AZ with Auto-Failover | Supported | Not supported in the traditional Memcached model |
| Read Replicas | Supported for read scaling and high availability | Not supported |
| Data Persistence | Supports persistence using AOF | Non-persistent |
| Backup and Restore | Supported | Available for Serverless |
| Data Structures | Supports Sets and Sorted Sets | Simple key-value data storage |
| Architecture | Supports different data structures and replication | Multi-threaded architecture |
| Data Partitioning | Supported through Redis configurations | Supports multiple nodes for data partitioning (sharding) |

---

# 23. ElastiCache Redis Use Case – Gaming Leaderboards

Redis can be used for gaming leaderboards.

## Why Redis?

Gaming leaderboards can involve computationally complex operations.

Redis Sorted Sets are useful because they provide:

- Uniqueness of elements.
- Ordering of elements.
- Ranking of elements.

### How Does It Work?

- Each time a new element is added, it is ranked in real time.
- Redis places the element in the correct order.
- This makes Redis useful for applications that need to maintain real-time leaderboards.

---

# 24. Common RDS Database Ports

The following are common default database ports.

| Database Engine | Default Port |
|---|---:|
| PostgreSQL | 5432 |
| MySQL | 3306 |
| Oracle SQL | 1521 |
| Microsoft SQL Server | 1433 |
| MariaDB | 3306 |
| Aurora PostgreSQL-Compatible | 5432 |
| Aurora MySQL-Compatible | 3306 |

---

# 25. Quick Revision

| Service / Concept | Main Purpose |
|---|---|
| Amazon RDS | Managed relational database service. |
| RDS Storage Auto Scaling | Automatically increases database storage when required. |
| Read Replicas | Improve read scalability by handling read workloads. |
| RDS Multi-AZ | Provides high availability and automatic failover. |
| RDS Custom | Provides additional access and customization of the OS and database. |
| Amazon Aurora | AWS relational database compatible with MySQL and PostgreSQL. |
| Aurora Reader Endpoint | Distributes connections across available Read Replicas. |
| Aurora Writer Endpoint | Connects applications to the primary database instance. |
| Aurora Custom Endpoint | Connects applications to a selected group of database instances. |
| Aurora Serverless | Automatically adjusts database capacity based on workload. |
| Aurora Global Database | Supports cross-Region replication and disaster recovery. |
| Babelfish | Helps SQL Server applications work with Aurora PostgreSQL. |
| Automated Backups | Supports point-in-time database recovery. |
| Manual Snapshots | User-created database backups retained as required. |
| Aurora Cloning | Creates a new database cluster using Copy-on-Write. |
| RDS Proxy | Manages and pools database connections. |
| ElastiCache | Provides managed in-memory caching. |
| Cache Hit | Requested data is available in the cache. |
| Cache Miss | Requested data is not available in the cache. |
| Lazy Loading | Loads data into the cache when requested. |
| Write-Through | Updates the cache when data is written to the database. |
| Session Store | Stores temporary user session information. |


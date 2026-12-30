# DNS and Amazon Route 53 – AWS SAA Notes

## 1. What is DNS?

**DNS (Domain Name System)** converts human-readable domain names into IP addresses that computers use to communicate.

For example:

When we type:

`www.google.com`

We can easily understand the domain name, but computers communicate using IP addresses.

DNS helps resolve the domain name to an IP address, such as:

`www.google.com` → `172.217.18.36`

*Note: This is an example IP address; Google's actual IP addresses can vary.*

**DNS is the backbone of the Internet.**

### DNS Hierarchical Naming Structure

DNS follows a hierarchical naming structure.

Example:

```text
.
└── com
    └── example.com
        ├── www.example.com
        └── api.example.com
```

Each level represents a part of the domain name.

---

## 2. DNS Terminologies

Consider this domain name:

`http://api.www.example.com.`

| Term | Meaning | Example |
|---|---|---|
| Root Domain | The root of the DNS hierarchy, represented by a dot (`.`) | `.` |
| Top-Level Domain (TLD) | The extension at the end of a domain | `.com`, `.in`, `.org`, `.gov` |
| Second-Level Domain (SLD) | The registered domain name immediately below the TLD | `example.com` |
| Subdomain | A name created under a domain | `www.example.com`, `api.example.com` |
| Fully Qualified Domain Name (FQDN) | The complete domain name, including its hierarchy | `api.www.example.com.` |

### Other Important DNS Terms

**1. Domain Registrar**

A company through which you register or purchase a domain name.

Examples:
- Amazon Registrar
- GoDaddy

**2. DNS Records**

Records that define how a domain name should be resolved.

Common types:
- A
- AAAA
- CNAME
- NS

**3. Zone File**

A file that contains DNS records for a domain.

**4. Name Server**

A server that provides DNS information and helps resolve DNS queries.

There are two important concepts:
- Authoritative Name Server
- Non-Authoritative Name Server

**5. Top-Level Domain (TLD)**

Examples:
- `.com`
- `.in`
- `.us`
- `.gov`
- `.org`

**6. Second-Level Domain (SLD)**

Examples:
- `amazon.com`
- `google.com`

---

## 3. How DNS Works

Let's understand DNS resolution using an example.

Assume you enter:

`www.example.com`

in your browser.

### Step-by-step DNS Resolution

**Step 1: Browser checks its cache**

The browser may already have the IP address stored in its DNS cache.

If the record is available and valid, it can use that result.

**Step 2: Local DNS Resolver**

If the browser does not have the answer, the request is sent to a DNS resolver.

This resolver is commonly provided by:
- Your Internet Service Provider (ISP)
- Your company
- Another configured DNS provider

The resolver may already have the answer in its cache.

**Step 3: Root DNS Server**

If the resolver does not have the answer, it can query a Root DNS Server.

The Root Server does not normally provide the IP address of `www.example.com`.

Instead, it directs the resolver towards the appropriate Top-Level Domain (TLD) name servers.

For example, it provides information about where to find the `.com` name servers.

**Step 4: TLD DNS Server**

The resolver queries the `.com` TLD name server.

The TLD server directs the resolver to the authoritative name servers responsible for `example.com`.

**Step 5: Authoritative DNS Server**

The resolver queries the authoritative name server for `example.com`.

This server contains the DNS records and provides the requested answer, such as the IP address associated with `www.example.com`.

**Step 6: DNS Caching**

The resolver stores the result in its cache for the configured TTL (Time To Live).

If another user or application requests the same domain while the cached record is still valid, the resolver can return the cached result without repeating the entire lookup.

**Step 7: Browser receives the IP address**

The resolver returns the IP address to the browser.

The browser can then connect to the destination server.

### DNS Resolution Flow

```text
User enters www.example.com
          |
          v
    Browser DNS Cache
          |
          | Not found
          v
    Local DNS Resolver
          |
          | Not cached
          v
      Root DNS Server
          |
          v
      .com TLD Server
          |
          v
 Authoritative Name Server
          |
          v
 IP address returned
          |
          v
    Resolver Cache
          |
          v
       Browser
          |
          v
 Connects to the server
```

**Important:** The DNS resolver performs the lookup process and follows referrals from Root to TLD to authoritative name servers. The Root and TLD servers generally provide referrals, not the final IP address of the requested website.

---

# Amazon Route 53

## 4. What is Amazon Route 53?

Amazon Route 53 is a highly available, scalable, fully managed and authoritative DNS service provided by AWS.

### Important Features

- **Highly Available:** Designed to provide reliable DNS services.
- **Scalable:** Can handle DNS queries at scale.
- **Fully Managed:** AWS manages the underlying DNS infrastructure.
- **Authoritative DNS:** You can create and manage DNS records for your domain.
- **Domain Registrar:** Route 53 can also be used to register domain names.
- **Health Checks:** Can monitor the health of resources and help Route 53 respond appropriately to DNS queries.

### Why is it called Route 53?

The name Route 53 refers to port **53**, the traditional port used by DNS.

DNS commonly uses:
- UDP port 53
- TCP port 53

---

## 5. Route 53 – DNS Records

DNS records define how DNS queries for a domain or subdomain should be answered.

Each Route 53 record contains:

| Field | Meaning | Example |
|---|---|---|
| Record Name | Domain or subdomain name | `www.example.com` |
| Record Type | Type of DNS record | `A`, `AAAA`, `CNAME` |
| Value | Destination or record value | `12.34.56.78` |
| Routing Policy | How Route 53 responds to queries | Weighted, Simple |
| TTL | How long a DNS resolver caches the record | 60 seconds |

### Common DNS Record Types

**Important for AWS SAA:**
- A
- AAAA
- CNAME
- NS

**Advanced record types:**
- CAA
- DS
- MX
- NAPTR
- PTR
- SOA
- TXT
- SPF
- SRV

---

## 6. Route 53 – Record Types

### 1. A Record

Maps a hostname to an IPv4 address.

**Example:**

```text
www.example.com → 12.34.56.78
```

When someone requests `www.example.com`, the DNS resolver can return the IPv4 address `12.34.56.78`.

### 2. AAAA Record

Maps a hostname to an IPv6 address.

**Example:**

```text
www.example.com → 2001:db8::1
```

### 3. CNAME Record

Maps one hostname to another hostname.

**Example:**

```text
www.example.com → example.com
```

The target hostname must resolve through an appropriate DNS record.

**Important CNAME restriction:**

You cannot create a CNAME record at the root of a DNS namespace, also called the Zone Apex.

For example:

- `www.example.com` → CNAME is allowed.
- `api.example.com` → CNAME is allowed.
- `example.com` → CNAME is not allowed at the Zone Apex.

### 4. NS Record

NS stands for Name Server.

It identifies the name servers responsible for a hosted zone.

**Example:**

When you create a hosted zone in Route 53, AWS provides name servers for that hosted zone.

You configure these name servers at your domain registrar so that DNS queries can reach Route 53.

---

## 7. Route 53 – Hosted Zones

A Hosted Zone is a container for DNS records that define how to route queries for a domain and its subdomains.

There are two types of Hosted Zones.

### 1. Public Hosted Zone

A Public Hosted Zone contains records that specify how to route traffic for publicly accessible domain names on the Internet.

**Example:**

```text
example.com
www.example.com
api.example.com
```

Suppose you host a website publicly and want users to access it using:

`www.example.com`

You can create a Public Hosted Zone and configure the required DNS records.

### 2. Private Hosted Zone

A Private Hosted Zone contains records used to resolve domain names within one or more associated VPCs.

It is used for internal applications and services.

**Example:**

```text
application1.company.internal
database.company.internal
```

Suppose you have an application running inside a private VPC.

You can use a Private Hosted Zone so that resources inside the associated VPCs can resolve internal domain names.

### Public vs Private Hosted Zones

| Feature | Public Hosted Zone | Private Hosted Zone |
|---|---|---|
| Purpose | Public DNS resolution | Internal DNS resolution |
| Used by | Internet users | Resources in associated VPCs |
| Example | `www.example.com` | `database.company.internal` |
| Visibility | Public DNS | Private network |

**Pricing note from the course:** The notes mention $0.50 per month per hosted zone. Actual charges can depend on current AWS pricing and usage.

---

## 8. Route 53 – Records TTL (Time To Live)

TTL determines how long a DNS resolver can cache a DNS record before it needs to query DNS again.

Let's understand this with an example.

Suppose you create this DNS record:

```text
www.example.com → 12.34.56.78
TTL = 60 seconds
```

When a user requests `www.example.com`, the resolver gets the IP address and caches it for 60 seconds.

During that period, another request can use the cached result.

After the TTL expires, the resolver may query DNS again to get an updated record.

### High TTL vs Low TTL

**High TTL – Example: 24 hours**

Advantages:
- Fewer DNS queries to Route 53.
- Lower DNS query volume.
- Cached records remain available longer.

Disadvantage:
- If you change the IP address, some users may continue using the old cached record until their cache expires.

**Low TTL – Example: 60 seconds**

Advantages:
- DNS changes can be reflected sooner after cached records expire.
- More flexibility when changing DNS records.

Disadvantages:
- More DNS queries to Route 53.
- Potentially higher DNS query costs.

### Example: Changing a Server IP

Initially:

```text
www.example.com → 12.34.56.78
TTL = 24 hours
```

You move your application to a new server:

```text
www.example.com → 98.76.54.32
```

If a resolver already cached the old IP address, it may continue returning that address until its cached record expires.

With a shorter TTL, resolvers can generally pick up the new record sooner.

### Important Points

- TTL controls DNS caching duration.
- High TTL means fewer DNS lookups but potentially slower propagation of changes.
- Low TTL means more frequent DNS lookups but quicker refresh after expiration.
- TTL is mandatory for standard DNS records, but Route 53 Alias records do not let you configure a TTL directly.

---

## 9. CNAME vs Alias Record

AWS resources such as Elastic Load Balancers and CloudFront distributions expose AWS hostnames.

For example:

```text
my-load-balancer-1234.us-east-2.elb.amazonaws.com
```

Suppose you want users to access your application using:

`myapp.example.com`

You can use a CNAME record or a Route 53 Alias record, depending on the situation.

### 1. CNAME Record

A CNAME points one hostname to another hostname.

**Example:**

```text
myapp.example.com
        |
        v
my-load-balancer-1234.us-east-2.elb.amazonaws.com
```

Important points:
- Points a hostname to another hostname.
- Can be used for subdomains.
- Cannot be used at the Zone Apex (root domain).

For example:
- `www.example.com` → CNAME allowed.
- `example.com` → CNAME not allowed at the root.

### 2. Alias Record

An Alias record is a Route 53-specific feature that points a DNS name to a supported AWS resource.

**Example:**

```text
example.com
     |
     v
Application Load Balancer
```

Important points:
- Works with the root domain (Zone Apex).
- Also works with subdomains.
- No additional Route 53 charge for Alias queries.
- Can be used with supported AWS resources.
- Supports health evaluation for eligible targets.
- You cannot configure its TTL directly; Route 53 controls it.

### CNAME vs Alias – Comparison

| Feature | CNAME | Alias |
|---|---|---|
| Points to | Another hostname | Supported AWS resource or supported DNS target |
| Root domain support | No | Yes |
| Subdomain support | Yes | Yes |
| TTL | Configurable | Controlled by Route 53 |
| Route 53 Alias query charge | Not applicable | No additional Alias query charge |
| AWS resource integration | Points to hostname | Native integration with supported AWS resources |

### Practical Example: Root Domain and Subdomain

Assume your domain is:

`example.com`

You want these two names to work:

```text
example.com
www.example.com
```

You can configure:

- `example.com` → Alias record pointing to an eligible AWS resource.
- `www.example.com` → CNAME record pointing to another hostname, or an Alias record where supported.

**Important:** Route 53 Alias records are not a general replacement for CNAME records. They work with supported AWS resources and certain supported DNS targets. You cannot simply create an Alias record for every EC2 instance DNS name.

---

# Route 53 Routing Policies

## 10. What are Route 53 Routing Policies?

Routing Policies define how Route 53 responds to DNS queries.

**Important: DNS routing is not the same as Load Balancer routing.**

- A Load Balancer routes actual application traffic to backend resources.
- Route 53 responds to DNS queries with DNS records.
- DNS does not directly route the application traffic.

### Route 53 supports these routing policies:

1. Simple
2. Weighted
3. Failover
4. Latency-based
5. Geolocation
6. Geoproximity
7. IP-based
8. Multi-Value Answer

---

## 11. Routing Policy – Simple

Simple Routing is the default routing policy.

It is typically used when you want to route DNS queries to a single resource.

### Example 1: Single Value

Suppose you have one EC2 instance:

```text
www.example.com → 12.34.56.78
```

When a user requests `www.example.com`, Route 53 returns that IP address.

### Example 2: Multiple Values

You can also specify multiple values in a Simple record.

For example:

```text
www.example.com
    ├── 12.34.56.78
    ├── 23.45.67.89
    └── 34.56.78.90
```

Route 53 can return multiple values in the DNS response. The client chooses which returned address to use.

### Important Points

- Simple Routing is the default policy.
- Typically used to route traffic to one resource.
- Can contain multiple values in the same record.
- If multiple values are returned, the client chooses one.
- Simple Routing cannot be associated with Health Checks.
- When using Alias with Simple Routing, specify only one AWS resource.

---

## 12. Routing Policy – Weighted

Weighted Routing allows you to control the proportion of DNS responses directed to different resources.

You assign a weight to each record.

### Example: Three EC2 Instances

Suppose you have three EC2 instances:

| EC2 Instance | Weight |
|---|---:|
| EC2-1 | 70 |
| EC2-2 | 20 |
| EC2-3 | 10 |
| **Total** | **100** |

The approximate distribution is:

- EC2-1 → 70%
- EC2-2 → 20%
- EC2-3 → 10%

### Formula

```text
Traffic percentage =
(Weight of a specific record / Sum of all weights) × 100
```

### Example: Weights Do Not Need to Add Up to 100

Suppose you configure:

| EC2 Instance | Weight |
|---|---:|
| EC2-1 | 80 |
| EC2-2 | 20 |
| EC2-3 | 15 |
| **Total** | **115** |

The approximate distribution becomes:

- EC2-1 → 80 / 115 = 69.57%
- EC2-2 → 20 / 115 = 17.39%
- EC2-3 → 15 / 115 = 13.04%

The weights do not need to add up to 100.

### Important Points

- Controls the percentage of DNS responses going to each resource.
- Each record receives a relative weight.
- Records must have the same name and type.
- Can be associated with Health Checks.
- A weight of `0` can be used to stop sending traffic to that resource when other records have non-zero weights.
- If all records have a weight of `0`, Route 53 returns the records with equal probability.

### Use Cases

**1. Application Testing**

Suppose you have an existing application and a new application version.

You can configure:
- Old version → Weight 90
- New version → Weight 10

This allows you to direct approximately 10% of DNS responses to the new version.

**2. Load Distribution Between Regions**

You can distribute DNS responses across resources in different AWS Regions using different weights.

---

## 13. Routing Policy – Latency-Based

Latency-Based Routing directs users to the AWS resource that provides the lowest latency based on measurements between users and AWS Regions.

The goal is to improve application response time.

### Example

Suppose your application is deployed in three AWS Regions:

```text
             Application
                  |
       -----------------------
       |          |          |
     India      USA       Germany
```

A user in Germany might receive the DNS response for the USA Region if AWS measurements indicate that the USA endpoint has the lowest latency for that user.

It does not always select the geographically closest Region.

### Important Points

- Routes DNS queries based on latency.
- Useful when application response time is important.
- Latency is based on measurements between users and AWS Regions.
- Can be associated with Health Checks.
- Health Checks can help Route 53 avoid unhealthy resources.

**Remember:** Lowest latency does not necessarily mean the shortest geographical distance.

---

## 14. Route 53 – Health Checks

Route 53 Health Checks help monitor the health of resources.

They can be used with routing policies to help Route 53 return DNS responses for healthy resources.

### Types of Health Checks

1. Health checks that monitor an endpoint.
2. Health checks that monitor other health checks (Calculated Health Checks).
3. Health checks that monitor CloudWatch Alarms.

### Example

Suppose you have three application servers:

```text
EC2-1 → Healthy
EC2-2 → Healthy
EC2-3 → Unhealthy
```

If the DNS records are configured with an appropriate health-check-based routing policy, Route 53 can avoid returning the unhealthy resource.

### Important Points

- HTTP health checks are for publicly accessible endpoints.
- Health checks can monitor applications, servers and other supported endpoints.
- Calculated Health Checks combine multiple health checks.
- CloudWatch Alarm-based health checks can help monitor conditions that are not directly reachable by public health checkers.
- Health Checks integrate with CloudWatch metrics.

---

## 15. Health Checks – Monitor an Endpoint

An endpoint health check monitors a resource using a configured protocol and endpoint.

Supported protocols:
- HTTP
- HTTPS
- TCP

### Example: Application Health Endpoint

Suppose your application has this health-check URL:

```text
https://www.example.com/health
```

When Route 53 health checkers request this endpoint, your application should return a successful response if it is healthy.

For example:

```text
HTTP Request
     |
     v
/health
     |
     v
HTTP 200 OK
     |
     v
Endpoint considered healthy
```

### Important Configuration Details

| Setting | Course-note detail |
|---|---|
| Health checkers | Around 15 global health checkers |
| Healthy/Unhealthy threshold | 3 by default |
| Default interval | 30 seconds |
| Faster interval | 10 seconds, at higher cost |
| Supported protocols | HTTP, HTTPS and TCP |
| Successful HTTP status codes | 2xx and 3xx |

The course notes also mention that Route 53 considers an endpoint healthy when more than 18% of health checkers report it as healthy.

Additional points:
- You can choose which health checker locations to use.
- You can configure health checks to pass or fail based on text in the first 5,120 bytes of the response.
- Configure your router or firewall to allow incoming requests from Route 53 Health Checkers.

### Example: Healthy Threshold

Suppose the healthy threshold is configured as 3.

The endpoint must meet the configured health-check success requirements to be considered healthy.

**Remember:** The threshold, interval and checker behavior are configuration and service details. Check current AWS documentation when using exact limits or preparing for a technical implementation.

---

## 16. Route 53 – Calculated Health Checks

Calculated Health Checks combine the results of multiple child health checks into one parent health check.

You can use:
- AND
- OR
- NOT

### Example

Suppose you have three health checks:

```text
Health Check 1 → Application Server
Health Check 2 → Database
Health Check 3 → Payment Service
```

You can create a Calculated Health Check that combines these results.

For example, if you use AND:

```text
Application Server → Healthy
Database           → Healthy
Payment Service    → Healthy
             |
             v
       Parent Healthy
```

If one child check fails, the parent health check can fail based on the configured logic.

### Important Points

- Combines multiple Health Checks into one.
- Supports AND, OR and NOT.
- Can monitor up to 255 child health checks.
- You can specify how many child checks must pass for the parent to pass.

### Use Case: Website Maintenance

Suppose you have multiple application endpoints and want to perform maintenance without causing every health check to fail.

You can use calculated health checks to define the conditions under which the parent health check remains healthy.

---

## 17. Health Checks – Private Hosted Zones

Route 53 health checkers operate outside your VPC.

Therefore, they cannot directly access private endpoints inside a VPC or private on-premises networks.

### Example

Suppose you have an EC2 instance:

```text
Private EC2 Instance
10.0.1.10
```

This instance is not publicly accessible.

A public Route 53 health checker cannot directly reach its private IP address.

### Solution: CloudWatch Alarm

You can use CloudWatch to monitor the private resource.

Flow:

```text
Private EC2 / Application
          |
          v
     CloudWatch Metric
          |
          v
     CloudWatch Alarm
          |
          v
 Route 53 Health Check
          |
          v
 DNS Routing Decision
```

### Important Points

- Public Route 53 health checkers cannot directly access private endpoints.
- CloudWatch metrics can monitor private resources.
- A CloudWatch Alarm can be associated with a Route 53 health check.
- This approach helps support health-based DNS decisions for private resources.

---

## 18. Routing Policy – Geolocation

Geolocation Routing directs users based on their geographical location.

You can configure routing based on:
- Continent
- Country
- US State

### Example: Website Localization

Suppose your company has a website used by customers around the world.

You want:
- Users in India to receive India-specific content.
- Users in Germany to receive German-specific content.
- Users in the USA to receive USA-specific content.

You can configure Geolocation Routing.

```text
                Route 53
                   |
       -------------------------
       |           |           |
     India       Germany      USA
       |           |           |
   India App   German App   USA App
```

### Important Points

- Routing is based on the user's geographical location.
- Different from Latency-Based Routing.
- Supports Continent, Country and US State-level configurations.
- If multiple locations overlap, the most specific matching location is selected.
- It is recommended to create a Default record for users who do not match any configured location.
- Can be associated with Health Checks.

### Use Cases

- Website localization.
- Displaying region-specific content.
- Restricting content distribution.
- Regional application delivery.

**Remember:**
- Geolocation → Based on where the user is located.
- Latency-based → Based on which AWS Region provides the lowest latency.

---

## 19. Routing Policy – Geoproximity

Geoproximity Routing directs traffic based on the geographical location of users and resources.

It also allows you to change the size of the geographical area that sends traffic to a particular resource using a bias value.

### What is Bias?

Bias allows you to expand or shrink the geographical area associated with a resource.

- Positive bias (1 to 99) → Expands the geographical area and sends more traffic towards that resource.
- Negative bias (-1 to -99) → Shrinks the geographical area and sends less traffic towards that resource.
- Bias of 0 → No adjustment to the geographical area.

### Example: Two AWS Regions

Suppose you have two application deployments:

```text
Region 1 → Mumbai
Region 2 → Frankfurt
```

Initially, both have a bias of 0.

You can change the bias for one resource to influence the geographical area that sends traffic to it.

For example:

```text
Mumbai    → Bias 0
Frankfurt → Bias 50
```

The positive bias expands the geographical area associated with Frankfurt.

This can cause more users to be directed towards Frankfurt, depending on their geographical location and the configured resources.

### Important Points

- Routes traffic based on the geographical location of users and resources.
- Bias controls the geographical coverage of a resource.
- Positive bias expands the area.
- Negative bias shrinks the area.
- AWS resources can be configured using an AWS Region.
- Non-AWS resources can be configured using Latitude and Longitude.
- You must use Route 53 Traffic Flow to use this feature.

---

## 20. Routing Policy – IP-Based Routing

IP-Based Routing directs DNS responses based on the client's IP address.

You provide:
- CIDR ranges for clients.
- Corresponding endpoints or locations.

### Example

Suppose your application receives requests from two ISP networks.

```text
ISP 1 → 192.0.2.0/24
ISP 2 → 198.51.100.0/24
```

You can configure IP-Based Routing so that:

```text
192.0.2.0/24
       |
       v
   Endpoint 1

198.51.100.0/24
       |
       v
   Endpoint 2
```

### Important Points

- Routing is based on the client's IP address.
- You provide client CIDR ranges and their corresponding endpoints.
- Useful for optimizing performance and reducing network costs.
- Can be used to direct users from a particular ISP to a specific endpoint.

---

## 21. Routing Policy – Multi-Value Answer

Multi-Value Answer Routing allows Route 53 to return multiple healthy resource values in response to a DNS query.

### Example

Suppose you have three application servers:

```text
EC2-1 → Healthy
EC2-2 → Healthy
EC2-3 → Unhealthy
```

Route 53 can return the values associated with healthy resources when the records are configured with health checks.

The DNS response can contain multiple healthy values.

### Important Points

- Used when routing DNS queries to multiple resources.
- Route 53 can return multiple values.
- Can be associated with Health Checks.
- Only healthy values are returned when health checks are configured.
- Up to 8 healthy records can be returned for each Multi-Value query.
- Multi-Value Answer Routing is not a replacement for an Elastic Load Balancer.

### Simple vs Multi-Value Answer

**Simple Routing:**

You can configure multiple values in one record, and the client chooses a returned value.

**Multi-Value Answer:**

Route 53 can return multiple healthy records, using health checks to exclude unhealthy resources.

**Remember:** Neither policy provides the same functionality as a dedicated Load Balancer.

---

# Domain Registration and DNS Management

## 22. Domain Registrar vs DNS Service

A Domain Registrar and a DNS Service are different things.

### Domain Registrar

A Domain Registrar is where you purchase or register your domain name.

Examples:
- GoDaddy
- Amazon Registrar

You typically pay an annual registration charge.

### DNS Service

A DNS Service manages the DNS records for your domain.

For example, you can manage:
- A records
- AAAA records
- CNAME records
- NS records

### Example: GoDaddy + Amazon Route 53

Suppose you purchase your domain from GoDaddy:

```text
example.com
```

But you want to manage the DNS records using Amazon Route 53.

This is possible.

You can:
1. Purchase your domain through GoDaddy.
2. Create a Hosted Zone in Route 53.
3. Copy the Route 53 name servers.
4. Open your domain settings in GoDaddy.
5. Update the domain's NS records to use the Route 53 name servers.

Now Route 53 can manage the DNS records for your domain.

### Important Point

**Domain Registrar ≠ DNS Service Provider**

A domain registrar usually provides basic DNS management features, but you can use a different DNS provider.

---

## 23. Third-Party Registrar with Amazon Route 53

If you purchase your domain from a third-party registrar, you can still use Route 53 as your DNS service provider.

### Practical Steps

**Step 1:** Purchase a domain from a third-party registrar such as GoDaddy.

Example:

```text
example.com
```

**Step 2:** Open Amazon Route 53.

**Step 3:** Create a Hosted Zone for:

```text
example.com
```

**Step 4:** Route 53 provides a set of authoritative name servers.

**Step 5:** Open the third-party registrar website.

**Step 6:** Update the domain's NS settings with the name servers provided by Route 53.

**Step 7:** Create and manage your DNS records inside Route 53.

### Flow

```text
       GoDaddy
   (Domain Registrar)
          |
          | NS Records
          v
     Amazon Route 53
      (DNS Service)
          |
          v
      DNS Records
          |
          v
  Application / Website
```

---

# Route 53 Hybrid DNS

## 24. What is Hybrid DNS?

Hybrid DNS allows DNS queries to be resolved between an AWS VPC and external networks.

These external networks can include:
- On-premises networks.
- Other VPCs.
- Peered VPCs.

### Route 53 Resolver

By default, Route 53 Resolver automatically handles DNS queries for:
- Local domain names for EC2 instances.
- Records in Private Hosted Zones.
- Public DNS names.

### Example

Suppose your company has:

1. An application running inside an AWS VPC.
2. A database running in an on-premises data centre.

The AWS application needs to resolve the database's internal domain name.

For example:

```text
database.company.internal
```

Hybrid DNS helps resolve DNS queries between AWS and your on-premises network.

### Network Connectivity

The networks can be connected through:
- AWS Direct Connect.
- AWS Site-to-Site VPN.
- VPC Peering, where applicable.

---

## 25. Route 53 – Resolver Endpoints

Route 53 Resolver Endpoints allow DNS queries to move between AWS and external DNS resolvers.

There are two main types:

### 1. Inbound Endpoint

An Inbound Endpoint allows DNS resolvers in your external network to resolve domain names for AWS resources.

For example:

Your on-premises network wants to resolve a private AWS domain:

```text
database.company.internal
```

The on-premises DNS resolver forwards the query to the Route 53 Resolver Inbound Endpoint.

The Inbound Endpoint allows the resolver to resolve records in associated Private Hosted Zones and other supported AWS DNS namespaces.

### Flow

```text
On-Premises Network
          |
          v
 On-Premises DNS Resolver
          |
          v
 Route 53 Inbound Endpoint
          |
          v
 Route 53 Resolver
          |
          v
 AWS Private DNS Records
```

**Remember:** Inbound means DNS queries are coming into AWS from your external network.

### 2. Outbound Endpoint

An Outbound Endpoint allows Route 53 Resolver to forward DNS queries from AWS to external DNS resolvers.

For example:

An EC2 instance inside an AWS VPC wants to resolve:

```text
database.company.internal
```

But this domain is managed by your company's on-premises DNS server.

Route 53 Resolver can forward the query through an Outbound Endpoint to the on-premises DNS resolver.

### Flow

```text
EC2 Instance in AWS VPC
          |
          v
    Route 53 Resolver
          |
          v
 Route 53 Outbound Endpoint
          |
          v
 On-Premises DNS Resolver
          |
          v
 DNS Response
```

**Remember:** Outbound means DNS queries are going out from AWS to an external DNS resolver.

### Inbound vs Outbound

| Feature | Inbound Endpoint | Outbound Endpoint |
|---|---|---|
| Direction | External network → AWS | AWS → External network |
| Purpose | Resolve AWS DNS names from external networks | Resolve external DNS names from AWS |
| Example | On-premises resolves an AWS private domain | EC2 resolves an on-premises domain |
| Main use | Access AWS DNS from on-premises | Forward AWS DNS queries to on-premises |

---

# Quick Revision – AWS SAA

## 26. Important DNS and Route 53 Concepts

| Topic | Remember |
|---|---|
| DNS | Converts domain names into IP addresses |
| Root DNS | Directs queries towards TLD name servers |
| TLD | Examples: `.com`, `.in`, `.org` |
| A Record | Maps hostname to IPv4 |
| AAAA Record | Maps hostname to IPv6 |
| CNAME | Maps hostname to another hostname |
| NS | Identifies authoritative name servers |
| Public Hosted Zone | Public DNS records |
| Private Hosted Zone | DNS records for associated VPCs |
| TTL | Controls DNS caching duration |
| Alias | Route 53 feature for supported AWS resources and targets |
| Simple | Default routing policy |
| Weighted | Distributes DNS responses based on relative weights |
| Latency-Based | Uses latency between users and AWS Regions |
| Failover | Supports primary and secondary DNS responses |
| Geolocation | Uses the geographical location of users |
| Geoproximity | Uses geographical location and bias |
| IP-Based | Uses client IP address ranges |
| Multi-Value Answer | Returns multiple healthy DNS values |
| Health Checks | Monitor resource health |
| Calculated Health Check | Combines multiple health checks |
| Inbound Endpoint | External DNS resolver queries AWS DNS |
| Outbound Endpoint | AWS forwards DNS queries to external DNS resolvers |

## 27. Important Differences to Remember

| Comparison | Key Difference |
|---|---|
| CNAME vs Alias | CNAME points to another hostname; Alias points to supported AWS resources or targets |
| Public vs Private Hosted Zone | Public DNS vs DNS within associated VPCs |
| Simple vs Weighted | Simple returns configured values; Weighted distributes responses according to weights |
| Latency vs Geolocation | Lowest latency vs user's geographical location |
| Geolocation vs Geoproximity | User location vs user/resource location with bias |
| Simple vs Multi-Value | Simple can return multiple values; Multi-Value supports health-check-based filtering |
| Registrar vs DNS Provider | Domain registration vs DNS record management |
| Inbound vs Outbound | External DNS queries enter AWS vs AWS forwards queries externally |

## 28. Important Examples for Exam Revision

1. **You cannot create a CNAME record for the root domain.** Use a Route 53 Alias record when the target is supported.
2. **You want to send 70% of DNS responses to one resource and 30% to another.** Use Weighted Routing.
3. **You want users to connect to the AWS Region with the lowest latency.** Use Latency-Based Routing.
4. **You want Indian users and German users to receive different website versions.** Use Geolocation Routing.
5. **You want to expand the geographical area associated with a resource.** Use Geoproximity with a positive bias.
6. **You want DNS responses to exclude unhealthy resources.** Use an appropriate routing policy with Health Checks.
7. **You want to combine multiple health checks.** Use Calculated Health Checks.
8. **You want on-premises systems to resolve AWS private DNS names.** Use an Inbound Resolver Endpoint.
9. **You want AWS resources to resolve on-premises DNS names.** Use an Outbound Resolver Endpoint.
10. **You purchased a domain from GoDaddy but want to manage DNS through AWS.** Create a Route 53 Hosted Zone and update the registrar's NS records.

---

**End of DNS and Amazon Route 53 Notes**
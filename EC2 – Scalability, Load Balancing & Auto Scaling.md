# EC2 – Scalability, Load Balancing & Auto Scaling

# 1. Scalability

## 1.1 What is Scalability?

Scalability means that an application or system can handle increased workloads by adapting to the greater load.

Scalability is related to High Availability, but both are different concepts.

There are two types of scalability:

1. Vertical Scalability
2. Horizontal Scalability

## 1.2 Vertical Scalability

Vertical scalability means increasing the size or capacity of an existing instance.

**Example:**

- Your application is currently running on a `t2.micro` instance.
- Scaling the application vertically means increasing the instance size to `t2.large`.

### Key Points

- Vertical scalability is very common for non-distributed systems, such as databases.
- RDS and ElastiCache are examples of AWS services that support vertical scaling.
- There is usually a limit to how much we can scale vertically because of hardware limitations.

## 1.3 Horizontal Scalability

Horizontal scalability means increasing the number of instances or systems running an application.

### Key Points

- Horizontal scaling implies distributed systems.
- It is very common for web applications and modern applications.
- It is easier to scale horizontally with cloud offerings such as Amazon EC2.

---

# 2. High Availability & Scalability for EC2

## 2.1 Vertical Scaling

Vertical scaling means increasing or decreasing the size of an EC2 instance.

It is also called **Scale Up / Scale Down**.

**Example:**

- From: `t2.nano` – 0.5 GB RAM, 1 vCPU.
- To: `u-12tb1.metal` – 12.3 TB RAM, 448 vCPUs.

## 2.2 Horizontal Scaling

Horizontal scaling means increasing or decreasing the number of EC2 instances.

It is also called **Scale Out / Scale In**.

AWS services used for horizontal scaling:

- Auto Scaling Group (ASG).
- Load Balancer.

## 2.3 High Availability

High Availability means running instances of the same application across multiple Availability Zones (Multi-AZ).

AWS services used to achieve this:

- Auto Scaling Group configured across multiple AZs.
- Load Balancer configured across multiple AZs.

---

# 3. Load Balancing

## 3.1 What is Load Balancing?

Load Balancers are servers that forward incoming traffic to multiple downstream servers, such as EC2 instances.

Instead of sending all incoming requests to a single EC2 instance, the Load Balancer distributes traffic across multiple instances.

A Load Balancer can also enforce stickiness using cookies.

## 3.2 Elastic Load Balancer (ELB)

An Elastic Load Balancer is a managed Load Balancer provided by AWS.

## 3.3 Why Use an Elastic Load Balancer?

An Elastic Load Balancer is a managed service, and AWS takes care of several responsibilities.

### Benefits

- AWS takes care of upgrades and maintenance.
- AWS manages the high availability of the Load Balancer.
- AWS provides configuration options to manage the Load Balancer.
- Setting up your own Load Balancer may cost less, but it requires much more effort and maintenance from your side.
- It is integrated with many AWS services and offerings.

### AWS Service Integrations

- EC2.
- EC2 Auto Scaling Groups.
- Amazon ECS.
- AWS Certificate Manager (ACM).
- CloudWatch.
- Route 53.
- AWS WAF.
- AWS Global Accelerator.

---

# 4. Load Balancer Health Checks

Health Checks are crucial for Load Balancers.

### Why Are Health Checks Required?

- They allow the Load Balancer to identify whether the EC2 instances receiving traffic are healthy and available to respond to requests.
- Health Checks are performed using a configured port and route.
- `/health` is a commonly used health-check route.

---

# 5. Types of Load Balancers in AWS

AWS provides four types of managed Load Balancers.

## 5.1 Classic Load Balancer (CLB)

- Version: V1 – Older generation.
- Introduced in 2009.
- Supports:
  - HTTP.
  - HTTPS.
  - TCP.
  - SSL (Secure TCP).

## 5.2 Application Load Balancer (ALB)

- Version: V2 – Newer generation.
- Introduced in 2016.
- Operates at Layer 7 (Application Layer).
- Supports:
  - HTTP.
  - HTTPS.
  - WebSocket.

## 5.3 Network Load Balancer (NLB)

- Version: V2 – Newer generation.
- Introduced in 2017.
- Operates at Layer 4 (Transport Layer).
- Supports:
  - TCP.
  - TLS (Secure TCP).
  - UDP.

## 5.4 Gateway Load Balancer (GWLB)

- Introduced in 2020.
- Operates at Layer 3 (Network Layer).
- Works with IP protocols and packets.

---

# 6. Load Balancer – Practical Demonstration

## 6.1 Security Group Configuration

In this demonstration, the Load Balancer can receive traffic from anywhere, but the EC2 instances should receive traffic only from the Load Balancer.

### 1. Load Balancer Security Group

Configure the Load Balancer's Security Group:

- Go to the Load Balancer Security Group.
- Open Inbound Rules.
- Configure the HTTP rule.
- Set the Source to `0.0.0.0/0` to allow traffic from anywhere.

### 2. EC2 Instance Security Group

Configure the EC2 instance Security Group:

- Go to the EC2 instance Security Group.
- Open Inbound Rules.
- Configure the HTTP rule.
- Set the Source as the Security Group associated with the Load Balancer.

This ensures that the EC2 instances receive HTTP traffic through the Load Balancer Security Group instead of allowing direct HTTP access from anywhere.

## 6.2 Key Pair While Creating an EC2 Instance

When creating an EC2 instance, a Key Pair is required when connecting through SSH using a key from your desktop.

However, AWS also provides EC2 Instance Connect.

For this practical exercise, since we are using Instance Connect, we can skip creating a Key Pair.

## 6.3 Create EC2 Instances for the ALB Demonstration

1. Create the EC2 instances.
2. While creating the instances, add the User Data script as before, using the file provided by the course.
3. Launch the instances.

## 6.4 Create an Application Load Balancer

1. After creating the EC2 instances, go to **EC2 → Load Balancers**.
2. Select **Create Load Balancer**.
3. Choose **Application Load Balancer**.
4. Create a Security Group with HTTP access from anywhere.
5. Create a Target Group.
6. Add the EC2 instances to the Target Group.
7. Complete the Load Balancer configuration.

A Target Group is a group of targets, such as EC2 instances, to which the Load Balancer forwards traffic.

## 6.5 Advanced Demonstration – Allow Access Only Through the Load Balancer

Initially, if the EC2 instances have an HTTP Security Group rule allowing traffic from anywhere, we can access the application directly using the Public IP of each EC2 instance.

However, we want users to access the application only through the Load Balancer.

### Steps

1. Open the Security Group associated with the EC2 instances.
2. Remove the HTTP inbound rule that allows traffic from anywhere (`0.0.0.0/0`).
3. Add an HTTP inbound rule that allows traffic only from the Load Balancer's Security Group.
4. Save the changes.

Now:

- Users can access the application through the Load Balancer.
- Users cannot directly access the application using the individual EC2 instance Public IP addresses through HTTP.
- The Load Balancer Security Group is the allowed source for HTTP traffic to the EC2 instances.

**Note:** If the EC2 instances were created using a Launch Wizard Security Group, make sure you edit the Security Group actually associated with the instances.

## 6.6 ALB Listener Rules

To configure rules for an Application Load Balancer:

1. Go to **Load Balancers**.
2. Select the Application Load Balancer.
3. Go to **Listeners**.
4. Select the required listener.
5. Open **Listener Rules**.
6. Click **Add Rule**.
7. Click **Add Condition**.

Conditions can be added using options such as:

- Host headers.
- Query parameters.
- Other available listener conditions.

---

# 7. Network Load Balancer (NLB)

## 7.1 What is a Network Load Balancer?

Network Load Balancers operate at Layer 4.

They allow us to forward TCP and UDP traffic to EC2 instances.

### Key Features

- Can handle millions of requests per second.
- Provides ultra-low latency.
- Has one static IP address per Availability Zone.
- Supports assigning Elastic IP addresses.
- Static IP addresses are helpful when specific IP addresses need to be whitelisted.
- Used when extreme performance is required or when handling TCP and UDP traffic.

## 7.2 ALB vs NLB – Target Groups and IP Addresses

- ALB supports target groups containing EC2 instances and IP addresses.
- NLB provides fixed IP addresses.
- ALB provides rules for handling HTTP-type traffic.

## 7.3 NLB Health Checks

Health Checks support the following protocols:

- TCP.
- HTTP.
- HTTPS.

## 7.4 Practical Demonstration – NLB Security Group Issue

An error may occur when using the same EC2 instances for both ALB and NLB demonstrations.

For example:

- The EC2 instances may already have a Security Group configuration that allows HTTP traffic only from the ALB Security Group.
- When the NLB tries to perform its Health Checks, the EC2 instances may become unhealthy because the required traffic is not allowed by the existing Security Group configuration.

To make it work in this demonstration:

- Check the Security Group rules associated with the EC2 instances.
- Add the required HTTP access for the NLB demonstration as well.

## 7.5 Additional Practical Exercise

Try creating the ALB as the Target Group for the NLB, since AWS provides the facility to use an ALB as an NLB target.

---

# 8. Gateway Load Balancer (GWLB)

## 8.1 What is a Gateway Load Balancer?

A Gateway Load Balancer is useful when we want traffic to be inspected before it reaches the application.

It allows us to deploy, scale, and manage a fleet of third-party network virtual appliances in AWS.

### Examples of Network Virtual Appliances

- Firewalls.
- Intrusion Detection Systems.
- Intrusion Prevention Systems.
- Deep Packet Inspection Systems.
- Payload manipulation systems.

## 8.2 Key Features

- Operates at Layer 3 (Network Layer).
- Works with IP packets.
- Combines the following functions:

### 1. Transparent Network Gateway

Provides a single entry and exit point for all traffic.

### 2. Load Balancer

Distributes traffic across the network virtual appliances.

### Protocol

- Uses the GENEVE protocol.
- Uses port `6081`.

## 8.3 Gateway Load Balancer – Target Groups

Gateway Load Balancer Target Groups can contain:

- EC2 instances.
- IP addresses – these must be private IP addresses.

---

# 9. Sticky Sessions (Session Affinity)

## 9.1 What are Sticky Sessions?

Sticky Sessions make sure that the same client is always redirected to the same EC2 instance behind a Load Balancer.

This helps ensure that the user does not lose their session data while interacting with the application.

### Key Points

- Stickiness is supported by Classic Load Balancer, Application Load Balancer, and Network Load Balancer.
- Network Load Balancer stickiness works without cookies.
- For CLB and ALB, the cookie used for stickiness has an expiration date that we can control.
- Enabling stickiness may create an imbalance in the traffic distribution across backend EC2 instances.

## 9.2 Types of Stickiness Cookies

The cookie types include:

1. Application-based cookie.
2. Custom application cookie.
3. Duration-based cookie.

## 9.3 How to Enable Stickiness

1. Go to **EC2 → Target Groups**.
2. Select the Target Group created for the ALB or the required Load Balancer.
3. Click **Actions**.
4. Select **Edit Attributes**.
5. Scroll down to the **Stickiness** section.
6. Enable stickiness and keep the default configuration for now.

## 9.4 How to Verify Sticky Sessions

1. Copy the DNS name of the Application Load Balancer.
2. Paste it into the browser.
3. Open the browser's Developer Tools.
4. Go to the **Network** tab.
5. Check the cookies associated with the requests.
6. Observe the cookie details to verify stickiness.

---

# 10. Cross-Zone Load Balancing

## 10.1 What is Cross-Zone Load Balancing?

Cross-Zone Load Balancing allows each Load Balancer node to distribute traffic evenly across all registered instances in all Availability Zones.

## 10.2 With Cross-Zone Load Balancing Enabled

When Cross-Zone Load Balancing is enabled, traffic is distributed across all registered EC2 instances in all Availability Zones.

### Example

Assume:

- There are 2 Availability Zones.
- AZ 1 has 2 EC2 instances.
- AZ 2 has 8 EC2 instances.
- There are 100 incoming requests.

With Cross-Zone Load Balancing enabled:

- All 100 requests are distributed across the 10 EC2 instances.
- Each EC2 instance receives approximately 10 requests.
- The distribution is based on the total number of registered instances across both AZs.

Therefore:

| Availability Zone | Number of EC2 Instances | Requests per Instance |
|---|---:|---:|
| AZ 1 | 2 | 10 |
| AZ 2 | 8 | 10 |

This ensures that requests are distributed evenly across all the EC2 instances, irrespective of the Availability Zone in which they are running.

## 10.3 Without Cross-Zone Load Balancing

When Cross-Zone Load Balancing is disabled, requests are distributed among the instances within the Availability Zone of the respective Load Balancer node.

Using the same example:

- AZ 1 has 2 EC2 instances.
- AZ 2 has 8 EC2 instances.
- There are 100 incoming requests.
- The requests are initially split equally between the two AZs, with 50 requests going to each AZ.

Now the distribution happens within each AZ:

**AZ 1:**

- 50 requests are distributed between 2 instances.
- Each instance receives 25 requests.

**AZ 2:**

- 50 requests are distributed between 8 instances.
- Each instance receives approximately 6.25 requests.

| Availability Zone | Number of EC2 Instances | Requests per Instance |
|---|---:|---:|
| AZ 1 | 2 | 25 |
| AZ 2 | 8 | 6.25 |

This creates an imbalance because the instances in AZ 1 receive more requests than the instances in AZ 2.

## 10.4 Cross-Zone Load Balancing – AWS Defaults and Charges

### Application Load Balancer (ALB)

- Enabled by default.
- Can be disabled at the Target Group level.
- No additional charges for inter-AZ data transfer in this context.

### Network Load Balancer (NLB) and Gateway Load Balancer (GWLB)

- Disabled by default.
- Inter-AZ data charges apply when Cross-Zone Load Balancing is enabled.

### Classic Load Balancer (CLB)

- Disabled by default.
- No additional inter-AZ data charges when enabled.

---

# 11. SSL/TLS – Basics

## 11.1 What is an SSL Certificate?

An SSL certificate allows traffic between clients and the Load Balancer to be encrypted while it is in transit.

This is called **in-flight encryption**.

### SSL and TLS

- SSL stands for **Secure Sockets Layer**. It was used to encrypt connections.
- TLS stands for **Transport Layer Security**. It is a newer version of the protocol.
- Nowadays, TLS certificates are mainly used, but people still commonly refer to them as SSL certificates.

## 11.2 Public SSL Certificates

Public SSL certificates are issued by Certificate Authorities (CAs).

### Examples of Certificate Authorities

- Comodo.
- Symantec.
- GoDaddy.
- GlobalSign.
- DigiCert.
- Let's Encrypt.

### Important Point

SSL/TLS certificates have an expiration date and must be renewed before they expire.

---

# 12. SSL – Server Name Indication (SNI)

## 12.1 What is SNI?

SNI stands for **Server Name Indication**.

SNI solves the problem of loading multiple SSL certificates onto a single web server to serve multiple websites.

### How Does It Work?

- SNI requires the client to indicate the hostname of the target server during the initial SSL handshake.
- Based on the hostname provided by the client, the server identifies and selects the correct certificate.
- If the server cannot find the correct certificate, it can return the default certificate.

## 12.2 SNI Support

- Supported by Application Load Balancer (ALB).
- Supported by Network Load Balancer (NLB).
- Supported by CloudFront.
- Not supported by Classic Load Balancer (CLB), which belongs to the older generation.

---

# 13. Connection Draining

## 13.1 What is Connection Draining?

Connection Draining allows requests that are already in progress to complete when an EC2 instance is being deregistered or becomes unhealthy.

### Different Names in AWS

- **Connection Draining:** Used for Classic Load Balancer (CLB).
- **Deregistration Delay:** Used for Application Load Balancer (ALB) and Network Load Balancer (NLB).

## 13.2 How Does It Work?

- When an EC2 instance is being deregistered, the Load Balancer stops sending new requests to that instance.
- Requests that are already being processed by the instance are given time to complete.
- This prevents ongoing requests from being interrupted immediately when an instance is removed from the Target Group.

## 13.3 Configuration

- The configurable time is between 1 and 3,600 seconds.
- Default value: 300 seconds.
- It can be disabled by setting the value to `0`.
- Use a lower value if your application requests are short.

---

# 14. Auto Scaling Group (ASG)

## 14.1 What is an Auto Scaling Group?

In real-world applications, the load on websites and applications can change over time.

In the cloud, we can create and remove servers quickly based on the application's requirements.

The goal of an Auto Scaling Group is to automatically manage the number of EC2 instances based on the workload.

## 14.2 Main Responsibilities of an ASG

### 1. Scale Out

Add more EC2 instances when the application load increases.

### 2. Scale In

Remove EC2 instances when the application load decreases.

### 3. Maintain Minimum and Maximum Capacity

Ensure that a minimum and maximum number of EC2 instances are running.

### 4. Automatically Register New Instances

Automatically register newly created EC2 instances with the associated Load Balancer.

### 5. Replace Unhealthy Instances

Re-create an EC2 instance if a previous instance is terminated or becomes unhealthy.

### Important Point

Auto Scaling Groups are free. We only pay for the underlying EC2 instances and other resources being used.

---

# 15. Auto Scaling Group Attributes

An Auto Scaling Group uses the following configurations and attributes.

## 15.1 Launch Template

A Launch Template contains the configuration required to launch EC2 instances.

Older Launch Configurations are deprecated.

### Launch Template Includes

- AMI.
- Instance Type.
- EC2 User Data.
- EBS Volumes.
- Security Groups.
- SSH Key Pair.
- IAM Roles for EC2 instances.
- Network and Subnet Information.

## 15.2 Other ASG Configurations

- Load Balancer Information.
- Minimum Size.
- Maximum Size.
- Initial Capacity.
- Scaling Policies.

---

# 16. Auto Scaling Groups – CloudWatch Alarms

It is possible to scale an Auto Scaling Group based on CloudWatch alarms.

## 16.1 How Does It Work?

- A CloudWatch alarm monitors a metric, such as Average CPU Utilization or a custom metric.
- Metrics such as Average CPU Utilization are calculated across the overall ASG instances.
- Based on the alarm condition, scaling actions can be triggered.

### Scaling Actions

**Scale Out:**

Increase the number of EC2 instances when the workload increases.

**Scale In:**

Decrease the number of EC2 instances when the workload decreases.

---

# 17. Auto Scaling Groups – Scaling Policies

Auto Scaling Groups support different scaling policies.

## 17.1 Dynamic Scaling

Dynamic Scaling adjusts the number of instances based on changing application workloads.

It includes the following types:

### 1. Target Tracking Scaling

- Simple to set up.
- Maintains a selected metric around a target value.

**Example:**

I want the average CPU utilization of the ASG to remain around 40%.

The Auto Scaling Group automatically adjusts the number of instances to maintain the target.

### 2. Simple Scaling / Step Scaling

Scaling actions are triggered when a CloudWatch alarm condition is met.

**Examples:**

- When a CloudWatch alarm is triggered because CPU utilization is greater than 70%, add 2 instances.
- When a CloudWatch alarm is triggered because CPU utilization is less than 30%, remove 1 instance.

## 17.2 Scheduled Scaling

Scheduled Scaling allows us to anticipate workload changes based on known usage patterns.

**Example:**

Increase the minimum capacity of the Auto Scaling Group to 10 instances at 5 PM on Fridays.

## 17.3 Predictive Scaling

Predictive Scaling continuously forecasts future workloads and schedules scaling actions in advance.

---

# 18. Good Metrics to Scale On

The following metrics can be used to determine when an Auto Scaling Group should scale.

## 18.1 CPUUtilization

- Measures the average CPU utilization across the EC2 instances.
- Useful when application workload is dependent on CPU usage.

## 18.2 RequestCountPerTarget

- Measures the number of requests received per EC2 instance.
- Useful for maintaining a stable number of requests per target.

## 18.3 Average Network In / Out

- Measures incoming and outgoing network traffic.
- Useful when the application is network-bound.

## 18.4 Custom Metrics

- Custom metrics can also be used for scaling.
- These metrics can be pushed to CloudWatch based on the application's requirements.

---

# 19. Quick Revision

| Concept | Meaning |
|---|---|
| Vertical Scaling | Increase or decrease the capacity of an existing instance. |
| Horizontal Scaling | Increase or decrease the number of instances. |
| High Availability | Run application instances across multiple AZs. |
| Load Balancer | Distributes incoming traffic across multiple targets. |
| Health Checks | Check whether targets are healthy and available. |
| ALB | Handles HTTP, HTTPS and WebSocket traffic at Layer 7. |
| NLB | Handles TCP, TLS and UDP traffic at Layer 4. |
| GWLB | Distributes traffic to network virtual appliances at Layer 3. |
| Sticky Sessions | Direct the same client to the same backend instance. |
| Cross-Zone Load Balancing | Distributes traffic across instances in multiple AZs. |
| SSL/TLS | Encrypts traffic while it is in transit. |
| SNI | Allows multiple SSL certificates to be used for multiple websites. |
| Connection Draining | Gives ongoing requests time to complete when a target is removed. |
| Auto Scaling Group | Automatically manages the number of EC2 instances. |
| Scale Out | Adds EC2 instances. |
| Scale In | Removes EC2 instances. |
| Predictive Scaling | Forecasts future workloads and scales in advance. |
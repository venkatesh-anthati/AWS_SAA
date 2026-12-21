# Amazon EC2 – Elastic Compute Cloud

## 1. Introduction to EC2

- EC2 stands for **Elastic Compute Cloud**.
- It is an **Infrastructure as a Service (IaaS)** offered by AWS.
- EC2 provides virtual servers, known as **EC2 Instances**, that allow us to run applications and workloads in the cloud.
- Instead of purchasing and maintaining physical servers, we can rent computing resources from AWS based on our requirements.

### EC2 and Related AWS Services

EC2 works with several other AWS services to provide a complete computing environment:

1. **EC2 – Elastic Compute Cloud**
   - Provides virtual machines to run applications and workloads.

2. **EBS – Elastic Block Store**
   - Provides persistent block-level storage for EC2 instances.

3. **EFS – Elastic File System**
   - Provides shared file storage that can be accessed by multiple EC2 instances.

4. **ELB – Elastic Load Balancing**
   - Distributes incoming application traffic across multiple targets, such as EC2 instances.

5. **ASG – Auto Scaling Groups**
   - Automatically increases or decreases the number of EC2 instances based on demand and scaling policies.

## 2. What Does EC2 Offer?

EC2 allows us to customise computing resources according to our application requirements.

### 2.1 Operating Systems

EC2 supports different operating systems, including:

- Linux
- Windows
- macOS (on supported dedicated Mac instance types)

### 2.2 Compute Capabilities

- We can select how much processing power is required.
- CPU capacity depends on the selected EC2 instance type.

### 2.3 Random Access Memory (RAM)

- We can select the amount of memory required by our application.
- Memory requirements depend on the workload.

### 2.4 Storage Capabilities

EC2 provides different storage options:

- **Network-attached storage:** EBS and EFS.
- **Instance store:** Temporary block storage physically attached to the host running the EC2 instance.

### 2.5 Networking

- EC2 instances have networking capabilities through virtual network interfaces.
- We can configure networking and connectivity using AWS networking services.

### 2.6 Security Groups

- Security Groups act as virtual firewalls for EC2 instances.
- They control inbound and outbound network traffic.

### 2.7 Bootstrap Script – EC2 User Data

- EC2 allows us to provide a bootstrap script through the **User Data** option while launching an instance.
- This script can automatically execute commands during the instance's initial boot.

**Bootstrapping:** Running initial configuration commands when a machine starts.

EC2 User Data can be used to automate tasks such as:

- Installing system updates.
- Installing required software.
- Downloading common files from the internet.
- Configuring applications and services.
- Performing other initial setup tasks.

By default, User Data scripts on Linux instances run during the first boot. They can be configured differently if required.

## 3. EC2 Instance Types

AWS provides different instance families to support different workloads.

### 3.1 General Purpose

- Suitable for a wide variety of workloads.
- Common examples include web servers and code repositories.
- Provides a balanced combination of:
  - Compute
  - Memory
  - Networking

### 3.2 Compute Optimized

- Suitable for workloads that require higher CPU performance.
- Used for compute-intensive applications and high-performance processing.

### 3.3 Memory Optimized

- Provides fast performance for workloads that process large datasets in memory.
- Suitable for memory-intensive applications.

### 3.4 Storage Optimized

- Suitable for workloads that require high read and write performance.
- Used when applications need frequent access to large datasets stored on local storage.

### 3.5 Accelerated Computing

- Uses hardware accelerators such as GPUs or specialised processors.
- Suitable for workloads such as machine learning, graphics processing and scientific computing.

### 3.6 HPC Optimized

- HPC stands for High Performance Computing.
- Designed for workloads that require high-performance processing and fast networking.
- Used in scientific simulations, complex calculations and research workloads.

## 4. Introduction to Security Groups

- Security Groups are fundamental to network security in AWS.
- They control how traffic is allowed into and out of EC2 instances.
- They contain rules that define which traffic is permitted.

### Important Points

- Security Groups control **inbound and outbound traffic**.
- Inbound rules control traffic entering an instance.
- Outbound rules control traffic leaving an instance.
- Rules can reference IP addresses, CIDR ranges or other Security Groups.
- Security Groups are stateful: response traffic for an allowed connection is automatically permitted.

### Common Ports

| Protocol / Service | Port |
|---|---:|
| SSH | 22 |
| FTP | 21 |
| SFTP | 22 |
| HTTP | 80 |
| HTTPS | 443 |
| RDP | 3389 |
| NFS (EFS) | 2049 |

## 5. Connecting to EC2 Using SSH in Windows

SSH stands for **Secure Shell**. It is used to securely connect to remote Linux servers.

### Prerequisites

- SSH client installed on Windows.
- EC2 instance launched and running.
- Public IP address or reachable network connection.
- Correct private key file (`.pem`).
- Security Group allowing SSH traffic on port 22 from your IP address.
- Correct username for the selected AMI.

### Check SSH Availability

Run the following command in PowerShell or Windows Terminal:

```bash
ssh
```

This checks whether the SSH command is available.

### Connect to an EC2 Instance

Navigate to the directory containing your `.pem` file, or provide its path.

```bash
ssh -i .\filename.pem ec2-user@<public-ip-address>
```

Replace:

- `filename.pem` with your private key filename.
- `ec2-user` with the correct username for your AMI.
- `<public-ip-address>` with the public IP address of your EC2 instance.

### Common EC2 SSH Usernames

- Amazon Linux: `ec2-user`
- Ubuntu: `ubuntu`
- Debian: `admin` (commonly used; verify the AMI)
- RHEL: `ec2-user`

### Test Internet Connectivity

```bash
ping google.com
```

This can help check DNS resolution and ICMP connectivity. A failed ping does not necessarily mean internet access is unavailable because ICMP traffic may be blocked.

## 6. IAM Roles with EC2

When applications running on EC2 need to access AWS services, we should avoid storing long-term AWS access keys and secret keys directly on the instance.

Instead, use an **IAM Role** attached to the EC2 instance.

### Why Use IAM Roles?

- Avoid hardcoding access keys and secret keys.
- Provide temporary credentials automatically to applications running on EC2.
- Follow the principle of least privilege.
- Reduce the risk of credential exposure and misuse.

### Steps to Attach an IAM Role to an EC2 Instance

1. Open the AWS IAM service.
2. Create an IAM Role.
3. Select AWS service as the trusted entity and choose EC2.
4. Attach the required permissions policy.
5. Create the role.
6. Open the EC2 service.
7. Select the required EC2 instance.
8. Click **Actions → Security → Modify IAM Role**.
9. Select the IAM Role.
10. Save the changes.

### Validate IAM Role Permissions

Run the following command from the EC2 instance:

```bash
aws iam list-users
```

This command lists IAM users if the attached role has the required `iam:ListUsers` permission.

**Important:** The AWS CLI must be installed and configured to use the instance role credentials. Do not configure personal access keys unnecessarily.

## 7. EC2 Instance Purchasing Options

AWS provides different purchasing options depending on workload requirements, duration and cost.

### 7.1 On-Demand Instances

- Pay for compute capacity based on actual usage.
- No long-term commitment is required.
- Suitable for unpredictable workloads.
- Billing can be per second for supported configurations, subject to AWS billing rules.

### 7.2 Reserved Instances

- Provide discounted pricing in exchange for a commitment, generally for one or three years.
- Suitable for predictable, long-running workloads.
- Reserved Instances are primarily a billing discount commitment, not a separate type of virtual machine.

There are two types:

**Standard Reserved Instances**
- Offer higher discounts.
- Have limited modification and exchange flexibility.
- Suitable when instance requirements are predictable.

**Convertible Reserved Instances**
- Offer flexibility to exchange the reservation for another configuration with different attributes, subject to AWS rules.
- Usually provide less discount than Standard Reserved Instances.

### 7.3 Savings Plans

- Provide discounted pricing in exchange for a commitment to a consistent amount of usage.
- Commitments are generally for one or three years.
- Example: Commit to $10 per hour of eligible compute usage.
- Offer flexibility depending on the Savings Plan type.

### 7.4 Spot Instances

- Use spare AWS EC2 capacity at discounted prices.
- Capacity availability and pricing can change.
- Instances can be interrupted when AWS needs the capacity back.
- Suitable for workloads that can tolerate interruptions.

Examples:
- Batch processing.
- Data analysis.
- Fault-tolerant workloads.

Not recommended for workloads that cannot tolerate interruptions without additional resilience mechanisms.

### 7.5 Dedicated Hosts

- A Dedicated Host is a physical server dedicated to a single AWS customer.
- Provides control over instance placement.
- Useful for workloads requiring specific licensing or hardware isolation.
- Other AWS customers do not share that host.

### 7.6 Dedicated Instances

- EC2 instances run on hardware dedicated to a single AWS customer.
- Other AWS customers do not share the underlying hardware.
- Unlike Dedicated Hosts, they do not provide the same level of control over physical host placement and visibility.

### 7.7 Capacity Reservations

- Reserve EC2 capacity in a specific Availability Zone.
- Can be created for any duration.
- Ensure capacity is available for matching instances in the selected Availability Zone.
- You pay for the reserved capacity whether you use it or not.

## 8. Spot Instance Requests

- Spot Instances allow us to use spare AWS EC2 capacity at discounted prices.
- A Spot Instance request can specify a maximum price, but AWS recommends using the default maximum price behaviour rather than trying to manually bid for capacity.
- Spot pricing varies depending on capacity and demand.

### Important Points

- If the Spot price exceeds the specified maximum price, the Spot Instance can be interrupted.
- Spot Instances can also be interrupted because AWS needs the capacity back.
- When AWS issues a Spot interruption notice, it generally provides a two-minute warning before interruption, where applicable.
- Depending on the interruption behaviour configured, an instance can be stopped, hibernated or terminated.

### Use Cases

- Batch jobs.
- Data analysis.
- Distributed processing.
- Workloads that can tolerate interruptions.

**Not ideal for:** Critical workloads or databases that cannot tolerate interruptions without suitable recovery and resilience mechanisms.

## 9. Spot Fleets

**Spot Fleet = Collection of Spot Instances + Optional On-Demand Instances**

- A Spot Fleet helps meet a target compute capacity using selected instance pools.
- It can use multiple instance types and Availability Zones.
- It can combine Spot and On-Demand capacity.
- The fleet follows configured capacity and allocation strategies.

### Spot Fleet Configuration

We can define possible launch pools based on:

- Instance type (example: `m5.large`).
- Operating system and AMI.
- Availability Zone.
- Other launch configuration requirements.

Multiple launch pools allow the fleet to choose from different available capacity options.

### Spot Fleet Allocation Strategies

**1. lowestPrice**
- Selects the pool with the lowest Spot price.
- Focuses on cost optimisation.

**2. diversified**
- Distributes instances across multiple pools.
- Helps reduce dependence on a single capacity pool.

**3. capacityOptimized**
- Selects pools based on available capacity.
- Helps reduce the risk of interruptions due to capacity shortages.

**4. priceCapacityOptimized**
- Prioritises pools with better available capacity and then considers price.
- Recommended for many workloads because it balances cost and interruption risk.

## 10. Key Concepts – Quick Revision

| Concept | Meaning |
|---|---|
| EC2 | Virtual servers in AWS |
| AMI | Template used to launch an EC2 instance |
| Instance Type | Defines compute, memory and networking capacity |
| EBS | Persistent block storage |
| EFS | Shared file storage |
| Instance Store | Temporary local storage |
| ELB | Distributes incoming traffic |
| ASG | Automatically adjusts EC2 instance capacity |
| User Data | Automates initial instance configuration |
| Security Group | Virtual firewall for EC2 |
| SSH | Secure remote access to Linux instances |
| IAM Role | Provides AWS permissions without hardcoded long-term credentials |
| Spot Instance | Uses spare EC2 capacity at discounted prices |
| Reserved Instance | Pricing commitment for predictable usage |
| Savings Plan | Discount based on committed compute usage |
| Dedicated Host | Physical server dedicated to one customer |
| Capacity Reservation | Reserves EC2 capacity in a specific Availability Zone |

## 11. Practical Learning

### Basic EC2 Operations

- [ ] Explore the EC2 dashboard.
- [ ] Understand EC2 instance types.
- [ ] Explore available AMIs.
- [ ] Launch a Linux EC2 instance.
- [ ] Understand the key pair configuration.
- [ ] Configure a Security Group.
- [ ] Connect to the instance using SSH.
- [ ] Run basic Linux commands.
- [ ] Stop and start an EC2 instance.
- [ ] Terminate an EC2 instance.

### Storage and Networking

- [ ] Create and attach an EBS volume.
- [ ] Understand EBS snapshots.
- [ ] Explore EFS and its use with EC2.
- [ ] Understand EC2 public and private IP addresses.
- [ ] Explore inbound and outbound Security Group rules.
- [ ] Understand how an EC2 instance communicates with the internet.

### Automation and IAM

- [ ] Launch an EC2 instance using User Data.
- [ ] Install software automatically using a bootstrap script.
- [ ] Create an IAM Role for EC2.
- [ ] Attach the role to an EC2 instance.
- [ ] Verify permissions using AWS CLI.
- [ ] Understand why IAM Roles are preferred over storing access keys.

### Pricing and Scaling

- [ ] Explore On-Demand pricing.
- [ ] Understand Reserved Instances and Savings Plans.
- [ ] Explore Spot Instances.
- [ ] Understand Spot Fleet allocation strategies.
- [ ] Explore Dedicated Hosts and Dedicated Instances.
- [ ] Understand Capacity Reservations.
- [ ] Explore Elastic Load Balancing.
- [ ] Understand Auto Scaling Groups.# Amazon EC2 – Additional Concepts

## 12. Public IP and Private IP Addresses

Networking mainly uses two types of IP address formats:

1. IPv4
2. IPv6

### 12.1 IPv4 and IPv6

**IPv4**
- IPv4 is the most commonly used IP addressing format.
- It uses a 32-bit address.
- It supports approximately 4.3 billion unique addresses in total.
- The publicly routable IPv4 address space is limited, and available addresses have become scarce.

IPv4 format:

```text
[0-255].[0-255].[0-255].[0-255]
```

Example:

```text
192.168.1.10
```

**IPv6**
- IPv6 is the newer IP addressing format.
- It uses 128-bit addresses.
- It provides a significantly larger address space than IPv4.
- It helps address IPv4 address exhaustion and supports the growing number of internet-connected devices, including IoT devices.

### 12.2 Public IP vs Private IP

**Public IP Address**

- A public IP address identifies a device or resource on the public internet.
- Public IPv4 addresses must be globally unique.
- Public IP addresses allow resources to communicate over the internet when the required networking and security configurations are in place.

**Private IP Address**

- A private IP address identifies a resource within a private network, such as an organisation's internal network or an AWS VPC.
- Private IP addresses do not need to be globally unique.
- Different organisations can use the same private IP address ranges without conflict.
- Private IP addresses are used for internal communication between resources.

### Private IPv4 Address Ranges

The following ranges are reserved for private IPv4 networking:

| Private IP Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

### How Private Machines Access the Internet

Private instances can access the internet through network translation and routing mechanisms.

- **NAT Gateway:** Allows resources in private subnets to initiate outbound internet connections without being directly reachable from the internet.
- **Internet Gateway:** Provides internet connectivity for resources in public subnets when routing and public addressing are correctly configured.

## 13. Elastic IP Address

An Elastic IP (EIP) is a static public IPv4 address provided by AWS.

### Why Do We Need an Elastic IP?

- When an EC2 instance is stopped and started, its automatically assigned public IPv4 address generally changes.
- Its private IPv4 address normally remains the same.
- If we need a consistent public IPv4 address, we can allocate an Elastic IP and associate it with the instance.

### Important Points

- An Elastic IP remains allocated to your AWS account until you release it.
- It can be associated with one resource at a time.
- It can be reassociated with another instance or network interface when required.
- AWS applies quotas to Elastic IP allocations. The default quota has historically been five per Region and can be requested for an increase.
- AWS charges for public IPv4 addresses, including Elastic IP addresses, subject to its current pricing rules.

### Failover Using Elastic IP

Elastic IPs can help with failover.

For example:
- Suppose your primary EC2 instance fails.
- You have another EC2 instance available.
- You can reassociate the Elastic IP with the backup instance.
- The same public IPv4 address can then be used by the backup instance.

This can reduce the need to update the public IP address in external systems.

### AWS Recommendation

Avoid using Elastic IP addresses unnecessarily.

Instead, consider:
- DNS names.
- Elastic Load Balancing.
- Other AWS networking services.

These solutions can provide better flexibility and availability depending on the application architecture.

### How to Create an Elastic IP

1. Open the EC2 Dashboard.
2. Navigate to **Network & Security → Elastic IPs**.
3. Click **Allocate Elastic IP address**.
4. Select the Amazon IPv4 address pool.
5. Click **Allocate**.

### How to Associate an Elastic IP with an EC2 Instance

1. Select the allocated Elastic IP.
2. Click **Actions → Associate Elastic IP address**.
3. Select the resource type (EC2 instance or network interface).
4. Select the required EC2 instance.
5. Select the private IP address.
6. Click **Associate**.

After association, the Elastic IP becomes the public IPv4 address used by the selected resource.

## 14. EC2 Placement Groups

Placement Groups allow us to control how EC2 instances are placed on the underlying AWS infrastructure.

They help us optimise workloads based on:
- Network performance.
- Low latency.
- High availability.
- Fault isolation.

AWS provides three main placement group strategies:

1. Cluster
2. Spread
3. Partition

AWS also provides **Placement Group Strategies for supported high-performance networking configurations**, but Precision Time is a separate EC2 capability, not a placement group strategy.

### 14.1 Cluster Placement Group

- EC2 instances are placed close together within a single Availability Zone.
- This helps provide low network latency and high network throughput between instances.
- Suitable for workloads that require fast communication between instances.

**Advantages**
- Low network latency.
- High network throughput.
- Suitable for tightly coupled applications.

**Disadvantages**
- Instances share a single Availability Zone.
- An Availability Zone failure can affect all instances in the placement group.
- Capacity constraints may affect launching additional instances.

**Use Cases**
- Big data processing.
- High-performance computing.
- Applications requiring high network throughput and low latency.

### 14.2 Spread Placement Group

- EC2 instances are placed on distinct underlying hardware.
- This reduces the risk of simultaneous hardware failures affecting multiple instances.
- Spread placement groups can span multiple Availability Zones.
- A maximum of seven running instances per Availability Zone is supported per spread placement group.

**Advantages**
- Reduces correlated hardware failures.
- Provides better fault isolation.
- Suitable for critical applications.

**Disadvantages**
- Limited to seven running instances per Availability Zone per placement group.

**Use Cases**
- Applications requiring high availability.
- Critical instances that must be isolated from hardware failures affecting other instances.

### 14.3 Partition Placement Group

- Instances are distributed across logical partitions.
- Each partition has its own set of racks.
- Instances in different partitions do not share the same racks.
- A partition failure can affect multiple EC2 instances within that partition but should not affect instances in other partitions.
- A partition placement group supports up to seven partitions per Availability Zone.
- Each partition can contain hundreds of EC2 instances, subject to service limits and capacity.

**Advantages**
- Provides hardware-level fault isolation between partitions.
- Supports large distributed workloads.
- Helps reduce the impact of rack-level failures.

**Use Cases**
- Hadoop.
- Cassandra.
- Kafka.
- Large distributed and big data applications.

### Placement Group Comparison

| Strategy | Main Purpose | Key Characteristic |
|---|---|---|
| Cluster | Performance | Instances placed close together |
| Spread | High availability | Instances placed on distinct hardware |
| Partition | Fault isolation | Instances distributed across isolated partitions |

## 15. Precision Time on EC2

EC2 supports high-precision time synchronisation for workloads that require accurate timekeeping.

### Important Points

- Instances can access high-precision time sources through supported AWS time synchronisation capabilities.
- Amazon Time Sync Service provides accurate time synchronisation.
- Supported instances and operating systems can use hardware-based time synchronisation features.
- PTP Hardware Clock and hardware packet timestamping are supported in certain configurations, including supported Linux environments.

**Use Cases**
- Financial applications.
- High-frequency trading systems.
- Applications requiring precise event timestamps.
- Distributed systems requiring accurate time synchronisation.

**Note:** Precision Time is an EC2 networking and time-synchronisation capability, not a placement group type.

## 16. ENI – Elastic Network Interface

An ENI is a virtual network interface attached to an EC2 instance.

Its primary purpose is to provide network connectivity and allow an EC2 instance to communicate with other resources.

### ENI Attributes

An Elastic Network Interface can have the following attributes:

- Primary private IPv4 address.
- One or more secondary private IPv4 addresses.
- One public IPv4 address associated with a private IPv4 address, when configured.
- Elastic IP association for a private IPv4 address.
- One or more Security Groups.
- A MAC address.
- A network interface ID.

### Important Points

- An ENI can be created independently and attached to an EC2 instance.
- Secondary ENIs can be detached and attached to another compatible EC2 instance, subject to AWS restrictions.
- ENIs are associated with a specific Availability Zone.
- A primary network interface cannot be detached from an instance.
- Secondary ENIs can help with failover and network separation.

### Real-Life Examples of ENI

#### 1. Separating Personal and Work Life – Traffic Isolation

**Day-to-day example:**

Imagine your phone has two SIM cards:

- SIM 1 is used for friends and family.
- SIM 2 is used for office communication.

You can apply different settings to each SIM without affecting the other.

**In AWS:**

- ENI 1 can handle normal website traffic.
- ENI 2 can be used for administrative access.
- Different Security Groups can be associated with the interfaces.
- This helps separate application traffic from administrative traffic.

#### 2. Moving Your Number When Your Phone Breaks – Fast Failover

**Day-to-day example:**

Imagine you have a removable SIM card.

If your primary phone stops working, you can move that SIM card to another phone and continue using the same number.

**In AWS:**

- Suppose your primary EC2 instance fails.
- A secondary ENI is attached to the primary instance.
- You can detach the secondary ENI and attach it to a compatible backup instance.
- The network interface retains its associated private IP addresses and Security Groups.

This helps maintain network identity during failover.

The primary ENI cannot be detached, so a secondary ENI is important for this particular design.

#### 3. Connecting Two Different Networks – Bridging Subnets

**Day-to-day example:**

Imagine a security guard at the entrance of a gated community.

The guard needs:
- A phone to communicate with people outside.
- An internal intercom to communicate with houses inside the community.

**In AWS:**

A firewall or network appliance can use multiple ENIs:

- One ENI connects to a public-facing subnet.
- Another ENI connects to a private internal subnet.

This allows the appliance to handle traffic between different network environments.

### ENI – Key Takeaway

You generally need one ENI for a normal EC2 instance.

A second ENI may be useful when you need:

- Network traffic separation.
- Fast failover.
- Multiple network connections.
- Network appliance or firewall configurations.

## 17. EC2 Hibernate

EC2 Hibernate allows an instance to preserve its in-memory (RAM) state when it is hibernated.

### What Happens During Hibernate?

- The contents of RAM are saved to a file on the root EBS volume.
- The instance is hibernated rather than performing a normal shutdown.
- When the instance resumes, the saved RAM state is restored.
- This can help applications continue from their previous in-memory state.
- Resume can be faster than a fresh operating system boot, depending on the workload.

### Important Requirements and Limitations

- The root EBS volume must be encrypted.
- The EC2 instance type and operating system must support hibernation.
- The instance must have sufficient root EBS storage to save its RAM contents.
- Hibernation must be enabled when launching the instance.
- Not every EC2 instance type or configuration supports hibernation.
- An instance can remain in the hibernated state for a maximum of 60 days.

### Supported Purchasing Options

EC2 Hibernate is supported for eligible configurations of:

- On-Demand Instances.
- Reserved Instances.
- Spot Instances, subject to supported configuration and interruption behaviour.

### Use Cases

- Long-running processing.
- Applications that need to preserve their RAM state.
- Services that take a long time to initialise.
- Workloads where restoring the previous in-memory state is useful.

### Hibernate vs Stop vs Reboot

| Operation | What Happens |
|---|---|
| Stop | Instance shuts down; RAM state is lost |
| Reboot | Operating system restarts; RAM state is lost |
| Hibernate | RAM state is saved to EBS and restored when resumed |

## 18. Key Concepts – Quick Revision

| Concept | Meaning |
|---|---|
| IPv4 | 32-bit IP addressing format |
| IPv6 | 128-bit IP addressing format |
| Public IP | Globally routable IP address |
| Private IP | IP address used within private networks |
| NAT Gateway | Allows private resources to initiate outbound internet connections |
| Elastic IP | Static public IPv4 address |
| Cluster Placement Group | Low latency and high network throughput |
| Spread Placement Group | Isolates instances on distinct hardware |
| Partition Placement Group | Separates instances into logical hardware partitions |
| Precision Time | Provides accurate time synchronisation |
| ENI | Virtual network interface attached to EC2 |
| EC2 Hibernate | Saves RAM state to encrypted EBS storage |

## 19. Practical Learning

### Public and Private IP

- [ ] Launch an EC2 instance.
- [ ] Identify its public and private IP addresses.
- [ ] Stop and start the instance.
- [ ] Observe what happens to its public and private IP addresses.
- [ ] Connect to the instance using its public IP.
- [ ] Understand how private instances communicate through a NAT Gateway.

### Elastic IP

- [ ] Allocate an Elastic IP.
- [ ] Associate it with an EC2 instance.
- [ ] Verify the public IPv4 address.
- [ ] Stop and start the instance.
- [ ] Verify that the Elastic IP remains associated.
- [ ] Disassociate and release the Elastic IP when finished.

### Placement Groups

- [ ] Explore Cluster Placement Groups.
- [ ] Explore Spread Placement Groups.
- [ ] Explore Partition Placement Groups.
- [ ] Understand their differences and use cases.
- [ ] Learn why different workloads require different placement strategies.

### Elastic Network Interface

- [ ] Explore the primary ENI of an EC2 instance.
- [ ] Identify its private IP address and MAC address.
- [ ] Create a secondary ENI.
- [ ] Attach it to an EC2 instance.
- [ ] Explore its Security Group configuration.
- [ ] Understand how a secondary ENI can be used for failover.

### EC2 Hibernate

- [ ] Understand the prerequisites for hibernation.
- [ ] Launch an eligible EC2 instance with hibernation enabled.
- [ ] Hibernate the instance.
- [ ] Resume the instance.
- [ ] Compare Hibernate, Stop and Reboot operations.
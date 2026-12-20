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
- [ ] Understand Auto Scaling Groups.
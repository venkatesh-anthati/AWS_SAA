# EBS, AMI & EFS – Elastic Storage

# 1. EBS – Elastic Block Store

## 1.1 What is EBS?

EBS (Elastic Block Store) is a network drive that can be attached to EC2 instances while they are running.

It allows an EC2 instance to persist its data even after the instance is terminated, as long as the EBS volume is retained.

Think of an EBS volume like a USB drive, but instead of being physically connected, it is a network-based USB drive.

### Key Points

- EBS is a network drive, not a physical drive.
- Since it is network-based, some network latency can be expected.
- An EBS volume can be detached from one EC2 instance and attached to another instance in the same Availability Zone.
- By default, an EBS volume can be attached to only one EC2 instance at a time. However, an instance can have multiple EBS volumes attached to it.
- EBS volumes are bound to a single Availability Zone (AZ).
- An EBS volume in one AZ can only be attached to instances in that same AZ.
- To move an EBS volume from one AZ to another, a snapshot must be used.
- EBS has provisioned capacity, such as size in GBs and IOPS. The capacity should be decided beforehand, and you are billed for the provisioned capacity.
- EBS volumes can be created and left unattached. They can be attached to an EC2 instance whenever required.

## 1.2 How to Create an EBS Volume

1. Go to the **EC2 Dashboard**.
2. In the left navigation panel, find **Elastic Block Store (EBS)**.
3. Click **Volumes**.
4. Create a new volume if one does not already exist.

## 1.3 How to Find the Availability Zone of an EC2 Instance

1. Go to **EC2 → Instances**.
2. Select the required instance.
3. Go to the **Networking** tab.
4. Find the Availability Zone (AZ) information.

## 1.4 How to Attach an EBS Volume to an EC2 Instance

1. Go to **EC2 → Volumes**.
2. Create a volume if one does not already exist.
3. Select the volume.
4. Click **Actions** at the top-right corner.
5. Select **Attach Volume**.
6. Select the EC2 instance to which you want to attach the volume.
7. Click **Attach Volume**.

## 1.5 How to Use a Newly Created or Attached EBS Volume

After attaching a newly created EBS volume to an EC2 instance, follow the practical steps to make the volume available for use.

**Learning reference:** Search for *How to format and mount an Amazon EBS volume on an EC2 instance*.

## 1.6 EBS – Delete on Termination

When an EC2 instance is created, its root EBS volume is set to **Delete on Termination** by default.

- When the EC2 instance is terminated, its root EBS volume will also be deleted by default.
- This setting can be modified later.
- An additional EBS volume created separately and attached to the instance will not be deleted when the instance is terminated, unless its **Delete on Termination** setting is enabled.

---

# 2. EBS Snapshots

## 2.1 What is an EBS Snapshot?

An EBS snapshot is a backup of an EBS volume at a particular point in time.

### Key Points

- It is not necessary to detach an EBS volume before creating a snapshot, but detaching it is recommended.
- Snapshots can be copied across different Availability Zones and AWS Regions.

## 2.2 EBS Snapshot Features

### 1. Snapshot Archive

- Snapshots can be moved to the archive tier.
- If an archived snapshot needs to be restored, it can take approximately **24–72 hours**.

### 2. Recycle Bin for EBS Snapshots

- The Recycle Bin allows deleted EBS snapshots to be retained for a specified period.
- Retention can be configured from **1 day to 1 year**.
- Rules can be configured to retain deleted snapshots so they can be recovered after accidental deletion.

### 3. Fast Snapshot Restore

- Fast Snapshot Restore forces the full initialization of a snapshot.
- This helps avoid latency when the volume is used for the first time.
- It comes at an additional cost ($$$).

## 2.3 How to Create an EBS Snapshot

1. Go to **EC2 → Volumes**.
2. Select the required EBS volume.
3. Click **Actions**.
4. Select **Create Snapshot**.

## 2.4 How to Copy an EBS Snapshot

1. Go to **EC2 → Snapshots**.
2. Select the snapshot.
3. Select the option to copy the snapshot.
4. Choose the destination AWS Region.

## 2.5 How to Create an EBS Volume from a Snapshot

1. Go to **EC2 → Snapshots**.
2. Select the required snapshot.
3. Click **Actions**.
4. Select **Create Volume from Snapshot**.

---

# 3. AMI – Amazon Machine Image

## 3.1 What is an AMI?

AMI stands for **Amazon Machine Image**.

An AMI is an image that contains the operating system, software, configuration, monitoring setup, and other required components.

We can build our own AMI or customize an existing one according to our requirements.

The main purpose of creating a customized AMI is to reduce boot and configuration time.

For example, if the required software is already installed and configured in an AMI, any EC2 instance launched using that AMI will have those components preconfigured according to our requirements and functionality.

## 3.2 Types of AMIs

We can launch an EC2 instance using an AMI from different sources:

1. **Public AMI:** An AMI provided by AWS.
2. **My AMIs:** An AMI that we have created ourselves.
3. **AWS Marketplace AMIs:** AMIs created by other providers and made available through the AWS Marketplace.

## 3.3 Practical Learning – Create Your Own AMI

**Example from the AWS SAA course by Stephen Maarek:**

1. Create an EC2 instance.
2. Configure it using the User Data script provided in the AWS SAA certification course.
3. While entering the User Data, exclude the last line of the script.
4. Launch the EC2 instance.
5. Once the instance is running, copy its Public IP.
6. Open the Public IP in a browser.
7. It should return the message:

`It works`

### Troubleshooting

If you encounter an error or the public link keeps loading continuously and returns an error:

1. Check the network interface of the EC2 instance.
2. Verify whether the network configuration is available.
3. Check the Security Groups associated with the network interface.
4. Verify whether HTTP port **80** is configured.

## 3.4 How to Create an AMI from an EC2 Instance

After creating and configuring the first EC2 instance:

1. Go to **EC2 → Instances**.
2. Select the instance.
3. Right-click the instance.
4. Go to **Image and Templates**.
5. Select **Create Image**.
6. Provide the required details and create the image.

## 3.5 How to View the Created AMI

1. Go to the EC2 Dashboard.
2. In the left navigation panel, click **AMIs**.
3. Find the AMI that you created.

## 3.6 How to Launch a New EC2 Instance Using Your Own AMI

1. Go to **EC2 → Instances**.
2. Click **Launch Instance**.
3. While selecting an AMI, choose **My AMIs**.
4. Select the newly created AMI.
5. Select the required Security Group, Key Pair, and other configurations.
6. Go to **Advanced Details → User Data**.
7. Copy the first three lines from the Stephen Maarek User Data script.
8. Also copy the last line that was excluded while creating the original EC2 instance.
9. Launch the new EC2 instance.
10. Once the instance is running, copy its Public IP.
11. Open the Public IP in a browser to validate the result.

---

# 4. EC2 Instance Store

If we need a high-performance hardware disk, we can use an **EC2 Instance Store**.

### Key Points

- EC2 Instance Store provides high-performance storage.
- Its storage is ephemeral, meaning the data is lost when the instance is stopped.
- There is also a risk of losing data if the underlying hardware fails.
- Backups and replication must be managed by the users.

---

# 5. EBS Volume Types

EBS volumes come in different types.

## 5.1 Types of EBS Volumes

- **gp2 / gp3 (SSD):** General Purpose SSD volumes that balance price and performance for a wide variety of workloads.
- **io1 / io2 Block Express (SSD):** High-performance SSD volumes for mission-critical workloads that require low latency or high throughput.
- **st1 (HDD):** Low-cost HDD volumes designed for frequently accessed, throughput-intensive workloads.
- **sc1 (HDD):** Lowest-cost HDD volumes designed for less frequently accessed workloads.

Only **gp2/gp3 and io1/io2 Block Express** can be used as boot volumes.

## 5.2 General Purpose SSD

- Cost-effective storage with low latency.
- Suitable for:
  - System boot volumes.
  - Virtual desktops.
  - Development and test environments.
  - Medium-sized databases.
  - Transactional workloads.

## 5.3 Provisioned IOPS (PIOPS) SSD

- Suitable for critical business applications that require sustained IOPS performance.
- Useful for applications that need more than 80,000 IOPS.
- Great for database workloads that are sensitive to storage performance and consistency.
- Supports EBS Multi-Attach.

## 5.4 EBS Multi-Attach – io1/io2 Family

EBS Multi-Attach allows the same EBS volume to be attached to multiple EC2 instances in the same Availability Zone.

### Key Points

- The same EBS volume can be attached to multiple EC2 instances in the same AZ.
- Each instance has full read and write permissions to the high-performance volume.
- Supports up to **16 EC2 instances** at a time.

### Use Case

- Used to achieve higher application availability in clustered Linux applications.
- Example: Teradata.

### Important Requirements

- Applications must manage concurrent write operations.
- A cluster-aware file system must be used.
- Standard file systems such as XFS and EXT4 are not suitable for this purpose.

---

# 6. EBS Encryption

## 6.1 What Happens When an EBS Volume Is Encrypted?

When we create an encrypted EBS volume, the following features are provided:

- Data at rest is encrypted inside the volume.
- Data in transit between the EC2 instance and the EBS volume is encrypted.
- All snapshots created from the encrypted volume are encrypted.
- All volumes created from those encrypted snapshots are also encrypted.
- Encryption and decryption are handled transparently. We do not need to perform them manually.
- Encryption has a minimal impact on latency.
- EBS encryption uses keys from AWS KMS (AES-256).
- Copying an unencrypted snapshot allows us to encrypt it.

## 6.2 How to Encrypt an Existing Unencrypted EBS Volume

If an EBS volume is not encrypted, we can create an encrypted version using a snapshot.

### Method 1: Copy the Snapshot and Enable Encryption

1. Go to **EC2 → Volumes**.
2. Select the unencrypted EBS volume.
3. Click **Actions → Create Snapshot**.
4. Go to **EC2 → Snapshots**.
5. Select the newly created unencrypted snapshot.
6. Click **Copy Snapshot**.
7. Enable encryption while copying the snapshot.
8. Create a new EBS volume from the encrypted snapshot.

### Method 2: Enable Encryption While Creating a Volume from a Snapshot

1. Go to **EC2 → Snapshots**.
2. Select the unencrypted snapshot.
3. Click **Actions → Create Volume from Snapshot**.
4. Select the encryption option or checkbox.
5. Create the volume.

The newly created EBS volume will be encrypted.

---

# 7. Amazon EFS – Elastic File System

## 7.1 What is EFS?

EFS stands for **Elastic File System**.

It is a managed NFS (Network File System) that can be mounted on multiple EC2 instances.

EFS works with EC2 instances across multiple Availability Zones. It can be mounted by instances in different AZs.

### Key Points

- Highly available.
- Scalable.
- More expensive than EBS (approximately 3 times the cost of gp2, as noted in the course).
- Pay-per-use.

## 7.2 EFS Use Cases and Features

### Use Cases

- Content management.
- Web serving.
- Data sharing.
- WordPress.

### Features

- Uses the NFSv4.1 protocol.
- Uses Security Groups to control access to EFS.
- Compatible with Linux-based AMIs, not Windows.
- Supports encryption at rest using KMS.
- Uses a POSIX file system (similar to Linux) with a standard file API.
- Automatically scales the file system.
- Uses a pay-per-use pricing model.
- No capacity planning is required.

---

# 8. EFS – Performance and Storage Classes

## 8.1 EFS Scalability

- Supports thousands of concurrent NFS clients.
- Supports 10 GB+/s throughput.
- Can automatically grow to a petabyte-scale network file system.

## 8.2 Performance Modes

Performance Mode is selected when creating the EFS file system.

### 1. General Purpose

- Default performance mode.
- Suitable for latency-sensitive workloads.
- Examples: Web servers and Content Management Systems (CMS).

### 2. Max I/O

- Provides higher throughput.
- Has higher latency.
- Suitable for highly parallel workloads.
- Examples: Big Data and media processing.

## 8.3 Throughput Modes

### 1. Bursting

- Throughput is based on the amount of storage.
- Example: 1 TB of storage provides 50 MiB/s baseline throughput, with bursting of up to 100 MiB/s.

### 2. Provisioned

- Allows us to set throughput independently of the storage size.
- Example: 1 GiB/s throughput for 1 TB of storage.

### 3. Elastic

- Automatically scales throughput up or down based on the workload.
- Supports up to 3 GiB/s for reads and 1 GiB/s for writes.
- Suitable for unpredictable workloads.

---

# 9. EFS Storage Classes

## 9.1 Storage Tiers

EFS provides storage tiers using lifecycle management.

Lifecycle management allows files to be moved between storage tiers after a specified number of days.

### 1. Standard

- Suitable for frequently accessed files.

### 2. Infrequent Access (EFS-IA)

- Lower storage cost.
- Additional cost when retrieving files.

### 3. Archive

- Suitable for rarely accessed data, such as data accessed only a few times each year.
- Approximately 50% cheaper, as noted in the course.

### Lifecycle Policies

- Lifecycle policies can be implemented to move files between storage tiers automatically.

## 9.2 Availability and Durability

### 1. Standard

- Multi-AZ storage.
- Suitable for production workloads.

### 2. One Zone

- Data is stored in a single Availability Zone.
- Suitable for development environments.
- Backup is enabled by default.
- Compatible with IA through **EFS One Zone-IA**.
- Can provide over 90% cost savings.

---

# 10. EBS vs EFS – Elastic Block Storage and Elastic File System

## 10.1 EBS – Elastic Block Store

- EBS volumes are generally attached to one EC2 instance at a time, except for Multi-Attach volumes in the io1/io2 family.
- EBS volumes are locked to a particular Availability Zone.
- With gp2, I/O performance increases when the disk size increases.
- With gp3 and io1, IOPS can be increased independently of disk size.

### To Move an EBS Volume Across Availability Zones

1. Take a snapshot of the EBS volume.
2. Restore the snapshot in another Availability Zone by creating a new volume there.

### Important Points

- EBS backups use I/O resources.
- Backups should not be run while the application is handling a lot of traffic.
- Root EBS volumes of EC2 instances are terminated by default when the EC2 instance is terminated. This setting can be disabled.

### Understanding EBS Snapshot Migration

```text
Availability Zone 1          Availability Zone 2

      EBS                         EBS
       |                           ^
       |                           |
       +------ Snapshot ----------+
                  |
                Restore
```

---

# 11. EBS vs EFS – Elastic File System

### EFS Key Points

- Can be mounted on hundreds of EC2 instances across multiple Availability Zones.
- Can be used to share website files, such as WordPress files, between instances.
- Supports Linux instances using POSIX.
- EFS has a higher price point than EBS.
- Can use storage tiers to reduce costs.

**Remember:** Understand the differences between EFS, EBS, and EC2 Instance Store.
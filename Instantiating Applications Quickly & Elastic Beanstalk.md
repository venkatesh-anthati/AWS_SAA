# Instantiating Applications Quickly & Elastic Beanstalk – AWS SAA Notes

## 1. Instantiating Applications Quickly

When launching a full application stack, such as EC2, EBS and RDS, it can take time to prepare everything before the application is ready.

We may need to:

- Install applications.
- Install operating system dependencies.
- Insert initial or recovery data.
- Configure all the required services.
- Launch the application.

We can take advantage of AWS to speed up this process.

Instead of configuring everything from scratch every time, we can prepare reusable resources and configurations.

---

## 2. Instantiating Applications Quickly – EC2 Instances

There are three approaches to launching EC2 instances quickly.

### 1. Golden AMI

A Golden AMI is a pre-configured Amazon Machine Image (AMI).

We install the required software and dependencies beforehand and then create an AMI from that configured EC2 instance.

Whenever we need another EC2 instance, we can launch it directly from the Golden AMI.

**Example:**

Suppose you need to launch 10 EC2 instances to run the same application.

Without a Golden AMI:

1. Launch an EC2 instance.
2. Install the operating system dependencies.
3. Install the application.
4. Configure the application.
5. Repeat the process for the remaining instances.

With a Golden AMI:

1. Launch one EC2 instance.
2. Install the required software and dependencies.
3. Configure the application.
4. Create a Golden AMI.
5. Launch the remaining EC2 instances using that AMI.

All the instances start with the same pre-installed software and configuration.

**Remember:** Golden AMI is commonly used when you want to launch pre-configured EC2 instances quickly.

### 2. Bootstrap Using User Data

User Data allows you to execute scripts when launching an EC2 instance.

It is useful for dynamic configurations that may change between launches.

**Example:**

Suppose you want to launch an EC2 instance and automatically install a web server.

You can provide a User Data script:

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
```

When the EC2 instance launches, the script installs and starts the Apache web server.

This avoids manually connecting to the EC2 instance and installing the application.

**Remember:** User Data is useful for automating installation and configuration during instance launch.

### 3. Hybrid Approach – Golden AMI + User Data

We can also combine Golden AMI and User Data.

- Golden AMI: Contains applications, operating system dependencies and common configurations installed beforehand.
- User Data: Handles dynamic configurations during instance launch.

**Example:**

Suppose you have a web application.

Your Golden AMI already contains:
- Operating system dependencies.
- Apache web server.
- Required application packages.

During launch, User Data can:
- Configure environment-specific values.
- Retrieve configuration information.
- Start or update application services.

This approach avoids repeating the entire installation process while still allowing dynamic configuration.

**Example from AWS:** Elastic Beanstalk uses managed infrastructure and deployment automation to simplify application deployment.

---

## 3. Instantiating Applications Quickly – RDS Databases

For RDS databases, we can restore from a snapshot instead of creating and configuring the database from scratch.

### Restore from a Snapshot

An RDS snapshot contains a backup of the database.

When you restore an RDS database from a snapshot, the restored database has the schemas and data captured in that snapshot.

**Example:**

Suppose you have an RDS database containing:

- Customer tables.
- Product tables.
- Order tables.
- Existing application data.

You want to create another database with the same initial data.

Instead of creating all the tables and inserting the data again:

1. Create a snapshot of the existing RDS database.
2. Restore the snapshot.
3. Use the restored database.

The restored database is created with the database contents captured in the snapshot.

**Remember:** RDS snapshot restoration helps you quickly create a database with existing schemas and data.

---

## 4. Instantiating Applications Quickly – EBS Volumes

For EBS volumes, we can restore from a snapshot.

An EBS snapshot is a point-in-time backup of an EBS volume.

When we create a new EBS volume from a snapshot, the volume contains the data captured in that snapshot.

### Example

Suppose you have an EBS volume containing:

- Application files.
- Configuration files.
- Required directories.
- Stored application data.

You want to create another volume with the same data.

Instead of formatting the new volume and copying everything manually:

1. Create a snapshot of the existing EBS volume.
2. Create a new EBS volume from that snapshot.
3. Attach the new volume to an EC2 instance.

The new volume contains the data from the snapshot, including its existing filesystem and formatting.

**Remember:** Restoring from an EBS snapshot saves time because you do not need to prepare and populate the volume from scratch.

---

## 5. Quick Revision – Instantiating Applications Quickly

| AWS Resource | Approach | Purpose |
|---|---|---|
| EC2 | Golden AMI | Launch pre-configured instances |
| EC2 | User Data | Automate installation and dynamic configuration |
| EC2 | Golden AMI + User Data | Combine pre-installed software with dynamic configuration |
| RDS | Restore from Snapshot | Create a database with existing schemas and data |
| EBS | Restore from Snapshot | Create a volume with existing filesystem and data |

---

# Elastic Beanstalk

## 6. Elastic Beanstalk – Overview

**AWS Elastic Beanstalk** is a developer-centric service that simplifies deploying and managing applications on AWS.

Normally, when deploying an application, we need to configure several AWS services, such as:

- EC2 instances.
- Auto Scaling Groups (ASG).
- Elastic Load Balancers (ELB).
- Security Groups.
- Application health monitoring.
- Other required infrastructure components.

Configuring all these components manually can take time.

Elastic Beanstalk simplifies this process.

We provide the application code and configure the required deployment options. Elastic Beanstalk automatically provisions and manages the underlying AWS infrastructure.

### Example: Deploying a Web Application

Suppose you have developed a web application and want to deploy it on AWS.

Without Elastic Beanstalk, you may need to:

1. Create EC2 instances.
2. Configure the required operating system and application environment.
3. Create an Auto Scaling Group.
4. Configure a Load Balancer.
5. Configure health monitoring.
6. Deploy the application.
7. Manage the infrastructure.

With Elastic Beanstalk:

1. Upload your application code.
2. Select the required platform and configuration options.
3. Deploy the application.
4. Elastic Beanstalk provisions the necessary infrastructure.
5. Your application becomes available through the environment's URL.

Elastic Beanstalk handles much of the infrastructure configuration automatically.

---

## 7. Elastic Beanstalk – AWS Components

Elastic Beanstalk uses AWS services that we have already studied.

For example:

```text
             Elastic Beanstalk
                     |
          -----------------------
          |          |          |
         EC2        ASG        ELB
          |
    Application Code
```

Depending on your configuration, Elastic Beanstalk can provision and manage components such as:

- EC2 – Runs your application.
- Auto Scaling Group – Automatically adjusts the number of EC2 instances.
- Elastic Load Balancer – Distributes incoming application traffic.
- Security Groups – Control network traffic.
- CloudWatch – Supports monitoring and logging.
- RDS – Can be used with your application database.

The exact resources created depend on your environment configuration.

---

## 8. Elastic Beanstalk – What Does AWS Manage?

Elastic Beanstalk is a managed service that automatically handles many infrastructure and deployment tasks.

It can manage:

1. Capacity provisioning.
2. Load balancing.
3. Auto Scaling.
4. Application health monitoring.
5. Instance configuration.
6. Application deployment.

### Developer's Responsibility

The developer is primarily responsible for the application code and its application-specific configuration.

Elastic Beanstalk handles much of the underlying infrastructure management.

However, we still have control over the configuration and can customize the environment.

**Remember:** Elastic Beanstalk does not remove the underlying AWS services. It makes them easier to provision and manage.

---

## 9. Elastic Beanstalk – CloudFormation Integration

One important point from the course is that Elastic Beanstalk uses AWS infrastructure resources that can be observed through AWS CloudFormation.

### Example

Suppose you create an Elastic Beanstalk environment with:

- EC2 instances.
- Auto Scaling Group.
- Load Balancer.
- Security Groups.

Elastic Beanstalk provisions the required infrastructure.

You can inspect the related CloudFormation stack to understand which resources are being created and managed.

CloudFormation helps you observe:

- Infrastructure resources created.
- Resource configuration.
- Resource creation status.
- Current stack status.
- Deployment-related infrastructure changes.

### Practical Understanding

```text
       Developer
           |
           v
    Application Code
           |
           v
   Elastic Beanstalk
           |
           v
   AWS Infrastructure
           |
   ---------------------
   |        |          |
  EC2      ASG        ELB
           |
           v
     CloudFormation
     Stack Details
```

**Remember:** Elastic Beanstalk provides the developer-friendly deployment experience, while CloudFormation helps manage and represent the underlying infrastructure as a stack.

---

## 10. Elastic Beanstalk – Pricing

Elastic Beanstalk itself does not have an additional service charge.

However, you pay for the underlying AWS resources used by your environment.

For example:

- EC2 instance charges.
- EBS storage charges.
- Load Balancer charges.
- RDS charges, if used.
- Other associated AWS resources.

**Example:**

If your Elastic Beanstalk environment creates two EC2 instances and one Load Balancer, you pay for those underlying resources according to their respective pricing.

---

## 11. Quick Revision – Elastic Beanstalk

| Topic | Remember |
|---|---|
| Elastic Beanstalk | Developer-centric application deployment service |
| Main purpose | Simplifies application deployment and infrastructure management |
| EC2 | Runs the application |
| ASG | Handles scaling |
| ELB | Distributes incoming traffic |
| CloudFormation | Represents and manages underlying infrastructure as a stack |
| Developer responsibility | Application code and application-specific configuration |
| Infrastructure management | Mostly handled by Elastic Beanstalk |
| Customization | Full control over supported environment configurations |
| Pricing | No additional Elastic Beanstalk service charge; pay for underlying resources |

### Important AWS SAA Exam Points

1. **You want to deploy an application without manually configuring EC2, Auto Scaling and Load Balancing.** Use Elastic Beanstalk.
2. **You want to launch pre-configured EC2 instances quickly.** Use a Golden AMI.
3. **You want to install software automatically during EC2 launch.** Use User Data.
4. **You want to combine pre-installed software with dynamic configuration.** Use Golden AMI + User Data.
5. **You want to create an RDS database with existing schemas and data.** Restore from an RDS snapshot.
6. **You want to create an EBS volume with existing data and formatting.** Restore from an EBS snapshot.

---

**End of Instantiating Applications Quickly & Elastic Beanstalk Notes**
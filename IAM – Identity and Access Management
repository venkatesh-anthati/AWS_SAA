# AWS – Identity and Access Management (IAM)

## 1. Introduction to AWS

**AWS (Amazon Web Services)** is a cloud service provider. It provides servers and various services that we can use on demand and scale easily based on our requirements.

---

## 2. IAM – Users and Groups

**IAM stands for Identity and Access Management.**

In IAM, we have:
- Root account
- Users
- Groups

### 2.1 Root Account

The root account is the primary account created when we sign up for AWS.

We should not use the root account frequently to access AWS. Instead, the recommended practice is to create a separate IAM user from the root account and use that user for regular AWS activities.

The root account has full administrative access to the AWS account. Therefore, it is better to avoid using it for everyday activities to prevent accidental deletions, unwanted changes, and other mistakes.

### 2.2 Users

Users are accounts created for individuals with the required permissions to access and perform activities in AWS.

### 2.3 Groups

Groups can basically be considered as a way of managing permissions based on different roles or responsibilities.

For example:
- Developers will have one set of permissions and access.
- Testers will have a different set of permissions and access.

Instead of creating and assigning permissions individually to every user, we can create groups and assign permissions at the group level.

For example, we can create a **Developer Group** and assign the required IAM permissions to that group.

Whenever a new developer joins the team, we simply add that user to the Developer Group. The user will get the permissions already assigned to the group.

Similarly, when a developer leaves the team, we can remove that user from the group.

This makes permission management easier because all developers generally require the same set of permissions. Instead of assigning permissions every time a new user is added, we simply add the user to the appropriate group.

**Important:** Groups can contain users, but one group cannot contain another group.

---

## 3. IAM Policies

Users and groups are assigned JSON documents called **Policies**.

These policies define the permissions of users and groups, specifying what actions they are allowed to perform in AWS.

---

## 4. How Can Users Access AWS?

There are three ways to access AWS:

1. **AWS Management Console:** Access AWS through the web interface. It is protected by a password and MFA (Multi-Factor Authentication).
2. **AWS Command Line Interface (CLI):** Access AWS services using commands. It is authenticated using access keys.
3. **AWS Software Development Kit (SDK):** Access AWS services programmatically through code. It is authenticated using access keys.

### 4.1 Access Keys

- Access keys are generated through the AWS Management Console.
- Users can manage their own access keys.
- Access keys are secret, just like passwords. Never share them with anyone.
- **Access Key ID** is similar to a username.
- **Secret Access Key** is similar to a password.

### 4.2 How to Create an Access Key

Follow the below steps to create an access key:

1. Go to **IAM**.
2. Select **IAM Users**.
3. Select the required user (for example, Venkatesh).
4. Open **Security Credentials**.
5. Scroll down to the **Access Keys** section.
6. Select **Create Access Key**.
7. Provide the required details.
8. Create the access key and download it in CSV format.

---

## 5. AWS CLI (Command Line Interface)

### 5.1 What is AWS CLI?

AWS CLI is a tool that enables us to interact with AWS services using commands in a command-line shell.

It provides direct access to the public APIs of AWS services.

### 5.2 Configure AWS CLI

Once the access key is created, we can use it to authenticate the AWS CLI installed on our desktop.

Run the following command:

```bash
aws configure
```

After executing this command, it will prompt you to enter the following details:

- **AWS Access Key ID:** Provide the Access Key ID.
- **AWS Secret Access Key:** Provide the Secret Access Key.
- **Default region name:** Enter the AWS region name, such as `us-east-1`.
- **Default output format:** You can skip this and the other optional prompts by pressing Enter.

### 5.3 Useful Commands

**1. Check whether AWS CLI is installed**

```bash
aws --version
```

This command helps us verify whether AWS CLI is installed on our computer.

**2. List IAM users**

```bash
aws iam list-users
```

This command displays the IAM users that are already created in the AWS account.

**3. List files in the current directory**

```bash
ls
```

This command displays the files and folders available in the current directory.

**4. Create a file and add content**

```bash
echo 'test' > demo.txt
```

This command creates a file named `demo.txt` and writes `test` into it.

Instead of opening Vim and then entering the content (which is a better approach when editing files), we can use the `echo` command when we want to create a file and add a record quickly.

**5. Read the contents of a file**

```bash
cat demo.txt
```

This is a read-only command that displays the contents of the file.

### 5.4 How to Download a File from the Cloud CLI

We can also download a file from the cloud CLI environment to our local computer.

Follow these steps:

**Step 1: Get the present working directory**

```bash
pwd
```

This command displays the path of the current working directory.

**Step 2: Download the file**

Once you have the path:

1. Go to the top-right corner of the cloud CLI.
2. Select **Actions**.
3. Select **Download File**.
4. Provide the path retrieved using the `pwd` command.
5. The file will be downloaded to your local computer.

---

## 6. IAM Roles – AWS Services

AWS services sometimes need to perform actions on our behalf. To perform those actions, they require the necessary permissions.

These permissions can be provided using **IAM Roles**.

For example, services such as:
- AWS Lambda
- Amazon EC2
- AWS CloudFormation

can be assigned IAM roles so that they have the required permissions to perform actions on our behalf.

**Example:**

Suppose we want to run a job every day at 5 o'clock.

We might be able to manage this manually for a few days, but there could be situations where we miss running the job because we are unavailable or for some other reason.

To avoid this, we can give the required permissions to AWS Lambda through an IAM role and configure the schedule using a cron expression.

Lambda can then take care of executing the job according to the configured schedule.

---

## 7. IAM Security Tools

IAM provides two important security tools:

1. IAM Credentials Report
2. IAM Access Advisor

### 7.1 IAM Credentials Report

The IAM Credentials Report is a CSV file that can be downloaded from AWS.

It contains account-level information about IAM users, such as:

- Details of all the users.
- When users last used their passwords.
- Whether their credentials are active.
- Other credential-related details.

**Where can we find it?**

Follow these steps:

1. Go to **IAM**.
2. Select **Access Reports** from the left-side menu.
3. Select **Credentials Report**.
4. Download the credentials report.

This report provides account-level information about IAM user credentials.

### 7.2 IAM Access Advisor

IAM Access Advisor provides user-level information about the AWS services a particular user has accessed.

For example, it shows details about services such as:
- EC2
- S3
- Other AWS services

It also displays services that the user has permission to access but has not actually used.

This information helps administrators identify unused permissions and remove unnecessary access.

By identifying and removing permissions that are no longer required, administrators can minimize unnecessary access and improve security.

**Where can we find it?**

Follow these steps:

1. Go to **IAM**.
2. Select **IAM Users**.
3. Select the required user (for example, Venkatesh).
4. Open the **Last Accessed** section.

This section provides details about the AWS services accessed by the user, as well as services that the user has access to but has not used.

**Use case:** IAM Access Advisor is useful for auditing user permissions and identifying unused service access.

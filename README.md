# AWS EC2 Windows Instance Lab

> This lab documents the process of launching a Windows EC2 instance using the :contentReference[oaicite:0]{index=0} (AWS) Management Console.

---

## 🎯 Lab Objective
The goal of this lab was to successfully launch a Windows-based EC2 instance, verify its running state, and confirm readiness for remote access.

---

## 🛠️ Services Used
- Amazon EC2
- Amazon VPC (default)
- Security Groups
- Key Pairs

---

## 📋 Prerequisites
- Active AWS account
- Permissions to create EC2 instances
- Secure local storage for key pair files
- System capable of Remote Desktop (RDP)

---

## 🚀 Lab Steps

### 1. Access the EC2 Dashboard
- Signed in to the AWS Management Console
- Navigated to the **EC2 Dashboard**

---

### 2. Launch a New Instance
- Clicked **Launch Instance**

---

### 3. Name/Tag & Choose an Amazon Machine Image (AMI)
- Reviewed available AMI options:
  - Amazon Linux
  - macOS
  - Windows
- Selected a **Windows AMI** for this lab

---

### 4. Select Instance Type
- Chose an instance type based on:
  - CPU requirements
  - Memory needs
  - Network performance
- Example instance types include `t2.micro` or `t3.micro` for basic workloads

---

### 5. Create and Download a Key Pair
- Created a new key pair
- Downloaded the `.pem` file
- Stored the file securely

> ⚠️ **Important:** The key pair cannot be downloaded again. Losing it may prevent access to the instance.

---

### 6. Review and Launch Instance
- Reviewed instance configuration details
- Verified settings were correct
- Clicked **Launch Instance**

---

### 7. Monitor Instance Status
- Clicked the **Instance ID hyperlink** after launch initiation
- Observed instance state:
  - **Instance State:** Running
  - **Status Checks:** Initializing

---

### 8. Verify Instance Readiness
- Waited until **Instance Status Checks** turned **green**
- Confirmed the instance was fully initialized
- Instance became ready for connection to the virtual machine

---

## ✅ Result
- Windows EC2 instance launched successfully
- Instance reached a healthy running state
- Virtual machine was ready for remote access via RDP

---

## 📝 Key Takeaways
- Learned how to launch a Windows EC2 instance
- Gained experience selecting AMIs and instance types
- Practiced key pair management
- Understood EC2 instance lifecycle states

---

## 🏁 Lab Status
**Completed Successfully** ✅


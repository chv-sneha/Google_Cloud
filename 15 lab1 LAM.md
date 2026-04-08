# Google Cloud Lab – Deploy LAMP Stack using Cloud Marketplace

## Lab Name
Google Cloud Fundamentals: Getting Started with Cloud Marketplace

---

# 1. Lab Goal

The goal of this lab is to learn how to **deploy a ready-made cloud solution using Google Cloud Marketplace**.

Instead of installing software manually, we deploy a **LAMP Stack** automatically on a **Compute Engine Virtual Machine**.

---

# 2. What is LAMP Stack

LAMP is a web server environment used to run dynamic websites.

| Component | Purpose |
|---|---|
| Linux | Operating system |
| Apache | Web server |
| MySQL | Database |
| PHP | Server-side programming language |
| phpMyAdmin | Tool to manage MySQL databases |

This combination allows developers to host and run websites.

---

# 3. What We Actually Did in This Lab

Normally setting up a web server requires many manual steps:

1. Create a server
2. Install Linux
3. Install Apache
4. Install MySQL
5. Install PHP
6. Configure database tools

This can take **1–2 hours manually**.

In this lab we used **Google Cloud Marketplace**, which deploys the entire environment automatically.

Google Cloud automatically:

1. Creates a virtual machine
2. Installs Linux
3. Installs Apache web server
4. Installs MySQL database
5. Installs PHP
6. Configures phpMyAdmin
7. Assigns a public IP

---

# 4. Architecture of What We Deployed

User requests flow like this:

User Browser  
↓  
Public IP Address  
↓  
Apache Web Server  
↓  
PHP Application  
↓  
MySQL Database

This is the basic architecture of a LAMP web application.

---

# 5. Lab Environment

The lab provides a temporary Google Cloud environment including:

- Temporary username
- Temporary password
- Temporary project ID
- Region and zone

Example configuration used:

Region: asia-east1  
Zone: asia-east1-b  

These resources exist only during the lab and are deleted when the lab ends.

---

# 6. Step-by-Step Process Used in the Lab

Step 1 – Start the Lab  
Click **Start Lab** in Google Skills.  
The system generates temporary login credentials.

Step 2 – Login to Google Cloud Console  
Click **Open Google Cloud Console**.  
Login using the temporary student account.

Important rules:
- Do not use your personal Google account
- Do not enable two factor authentication
- Do not activate free trial

Step 3 – Open Cloud Marketplace  
Inside the console open:

Navigation Menu → Marketplace

Cloud Marketplace contains ready-to-deploy cloud solutions.

Step 4 – Search LAMP Stack  
In the search bar type:

LAMP

Select:

LAMP Stack (Google Click to Deploy)

Step 5 – Start Deployment  
Click the following buttons:

GET STARTED  
AGREE  
DEPLOY

If prompted enable APIs:

- Compute Engine API
- Infrastructure Manager API

Step 6 – Configure Virtual Machine  

Set configuration:

Zone → asia-east1-b  
Machine Series → E2  
Machine Type → e2-medium  

Leave all other settings as default.

Click **Deploy**.

Step 7 – Google Deploys Infrastructure  

Google automatically:

- Creates Compute Engine VM
- Installs LAMP stack
- Configures networking
- Assigns public IP

Deployment status shows:

lamp-1 is being deployed

After completion:

lamp-1 has been deployed

Step 8 – Verify Deployment  

Open the VM instance:

lamp-1-vm

Click **Site URL**.

A browser page opens showing:

Congratulations  
Apache HTTP Server is running

This confirms the LAMP stack was deployed successfully.

---

# 7. Result

We successfully deployed a **complete web server environment** using:

Google Cloud Marketplace  
Compute Engine Virtual Machine  
LAMP Stack

This server can now host web applications using Apache, PHP and MySQL.

---

# 8. Key Concepts Learned

Google Cloud Marketplace allows developers to:

- Deploy infrastructure quickly
- Use preconfigured environments
- Avoid manual installation
- Launch production ready systems in minutes

It is commonly used to deploy:

- Web servers
- WordPress
- Databases
- Kubernetes clusters
- AI services

---

# 9. One Line Summary

This lab demonstrates how to **deploy a LAMP web server on Google Cloud using Cloud Marketplace and a Compute Engine VM**.
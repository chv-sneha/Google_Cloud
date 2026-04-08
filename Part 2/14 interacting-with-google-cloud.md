# Interacting with Google Cloud – Google Cloud Fundamentals

## Introduction

There are **four main ways to access and interact with Google Cloud**.

These methods allow users to manage resources, deploy applications, monitor systems, and automate operations.

The four methods are:

1. Google Cloud Console  
2. Google Cloud SDK and Cloud Shell  
3. APIs (Application Programming Interfaces)  
4. Google Cloud Mobile App  

---

# 1. Google Cloud Console

The **Google Cloud Console** is a **web-based graphical user interface (GUI)** used to manage Google Cloud resources.

It provides a simple interface for deploying, monitoring, and managing cloud services.

With the Google Cloud Console, users can:

- Deploy cloud resources
- Scale applications
- Diagnose production issues
- View and manage resources
- Monitor resource health
- Set budgets to control spending

Additional features include:

- A **search tool** to quickly locate resources
- Ability to **connect to virtual machines via SSH directly in the browser**

This is the **most commonly used interface for beginners**.

---

# 2. Google Cloud SDK and Cloud Shell

Another way to interact with Google Cloud is through **command-line tools**.

## Google Cloud SDK

The **Google Cloud SDK** is a collection of tools used to manage Google Cloud resources and applications.

It includes command-line tools such as:

- **gcloud CLI** – main command-line interface for Google Cloud
- **bq** – command-line tool for managing **BigQuery**

When installed locally, the SDK tools are located in the **bin directory**.

These tools allow users to:

- Manage cloud resources
- Deploy applications
- Automate operations using scripts

---

## Cloud Shell

**Cloud Shell** provides command-line access to Google Cloud directly from a **web browser**.

Cloud Shell features:

- Runs on a **Debian-based virtual machine**
- Includes a **persistent 5 GB home directory**
- Comes with **Google Cloud SDK preinstalled**
- Automatically **authenticated with Google Cloud**
- Always **up-to-date**

Cloud Shell allows users to manage resources **without installing any tools locally**.

---

# 3. APIs (Application Programming Interfaces)

Google Cloud services provide **APIs** that allow developers to interact with services programmatically.

This means applications and scripts can **control cloud resources using code**.

Example uses:

- Automatically creating virtual machines
- Managing storage
- Deploying applications
- Monitoring systems

---

## Google APIs Explorer

Google Cloud Console includes a tool called **Google APIs Explorer**.

This tool allows users to:

- View available APIs
- Check API versions
- Test APIs interactively
- Experiment with APIs that require authentication

---

## Client Libraries

To simplify development, Google provides **Cloud Client Libraries and API Client Libraries**.

These libraries make it easier to use Google Cloud services in code.

Supported programming languages include:

- Java
- Python
- PHP
- C#
- Go
- Node.js
- Ruby
- C++

These libraries handle many low-level tasks, making development easier.

---

# 4. Google Cloud Mobile App

Google also provides a **mobile application** to manage Google Cloud resources.

The Google Cloud app allows users to perform several operations from their phones.

Users can:

- Start and stop **Compute Engine instances**
- Connect to instances using **SSH**
- View **instance logs**
- Start and stop **Cloud SQL instances**
- Monitor deployed **App Engine applications**

---

## Monitoring and Alerts

The mobile app also provides monitoring and alert features.

Users can:

- View **billing information**
- Receive **budget alerts**
- Monitor system performance

Customizable graphs can display metrics such as:

- CPU usage
- Network usage
- Requests per second
- Server errors

The app also supports **alerts and incident management**.

---

# Downloading the Google Cloud App

The Google Cloud mobile app can be downloaded from:

https://cloud.google.com/app

---

# Key Takeaway

Google Cloud can be accessed and managed using multiple tools depending on user needs:

- **Google Cloud Console** → Web-based graphical interface  
- **Google Cloud SDK & Cloud Shell** → Command-line management  
- **APIs & Client Libraries** → Programmatic control through code  
- **Google Cloud Mobile App** → Monitoring and management from mobile devices
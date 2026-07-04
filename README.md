# 01-jenkins-setup

A production-grade, highly available (HA), and auto-scaling Jenkins architecture deployed on AWS. This repository contains the complete configuration and scripts required to orchestrate a resilient Jenkins master/worker infrastructure.

## 🏗️ Architecture Design
The infrastructure leverages an Application Load Balancer to distribute user traffic to a Jenkins Controller sitting inside an Auto Scaling Group, backed by persistent data storage via Amazon EFS.

## Setup Architecture 

![jenkins-ha](https://user-images.githubusercontent.com/106984297/226690774-66731923-a2cd-45cc-b387-c959e5b713c1.png)

## 🛠️ Key Features
* **High Availability:** Distributed across multiple AWS Availability Zones.
* **Auto-Scaling:** Automatically provisions and de-provisions Jenkins instances based on workload demands.
* **Resilient Storage:** Uses persistent decoupled storage to ensure zero data loss during instance termination.

## 🚀 Getting Started

### Prerequisites
Before deploying, ensure you have the following configured:
* An active **AWS Account** with appropriate IAM permissions.
* **AWS CLI**, **Terraform**, **Packer**, and **Ansible** installed.

### Step-by-Step Deployment
1. Clone this repository to your local development environment.
2. Review and configure the custom setup scripts located in the root directory.
3. Follow the infrastructure execution plan detailed in the walkthrough guide below.
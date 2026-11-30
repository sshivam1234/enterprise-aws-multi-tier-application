# **Common AWS Issues and Troubleshooting**

## **1. Overview**

This document covers common issues that may occur while deploying and managing the Enterprise AWS Multi-Tier Application infrastructure.

It includes troubleshooting steps for:

- EC2 instances
- Application Load Balancer
- Auto Scaling
- RDS MySQL
- EFS
- NAT Gateway
- Security Groups
- Network Connectivity

The purpose of this document is to identify common infrastructure problems, understand their root causes, and apply appropriate solutions.

## **2. General Troubleshooting Workflow**

The following flowchart represents the general troubleshooting process followed while managing the AWS infrastructure.

```mermaid
flowchart TD
    A["Application Issue"] --> B["Check EC2 Instance"]
    B --> C["Check Nginx Service"]
    C --> D["Check Port 80"]
    D --> E["Check Security Group"]
    E --> F["Check ALB Target Health"]
    F --> G{"Target

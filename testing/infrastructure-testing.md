## **3. AWS Infrastructure Testing Architecture Diagram**

The following diagram represents the overall AWS infrastructure and the testing flow of the Enterprise Multi-Tier Application.

```mermaid
flowchart TB
    U["Internet Users"] --> IGW["Internet Gateway"]
    U --> ALB["Application Load Balancer<br/>Enterprise-ALB"]

    subgraph VPC["Enterprise-VPC - 10.0.0.0/16"]
        subgraph PUBLIC["Public Subnets"]
            ALB
            BASTION["Bastion Host<br/>Enterprise-Bastion-Host"]
            NAT["Regional NAT Gateway"]
        end

        subgraph PRIVATE["Private Application Subnets"]
            APP1["Application EC2<br/>Enterprise-App-Server-1"]
            APP2["Application EC2<br/>Auto Scaling Instance"]
            TG["Target Group<br/>Enterprise-App-TG"]
        end

        subgraph DATABASE["Database Layer"]
            RDS["Amazon RDS<br/>MySQL"]
        end

        APP1 --> EBS["Amazon EBS<br/>Block Storage"]
        APP1 --> EFS["Amazon EFS<br/>Shared Storage"]
        APP2 --> EFS

        APP1 --> RDS
        APP2 --> RDS

        BASTION --> APP1
        ALB --> TG
        TG --> APP1
        TG --> APP2
        NAT --> APP1
    end

    APP1 --> S3["Amazon S3<br/>Application Files and Backups"]
    APP2 --> S3

    APP1 --> CW["Amazon CloudWatch<br/>CPU Monitoring"]
    CW --> ALARM["CPU Alarm<br/>Above 70%"]

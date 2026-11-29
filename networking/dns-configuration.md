# **AWS VPC DNS Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

Amazon VPC provides DNS features that allow resources inside a VPC to resolve domain names into IP addresses.

In this project, DNS Resolution and DNS Hostnames are enabled for the Enterprise-VPC.

These settings help AWS resources communicate using DNS names instead of depending only on IP addresses.

## **2. VPC Details**

| Configuration | Value |
|---|---|
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| VPC CIDR | `10.0.0.0/16` |
| AWS Region | `ap-south-1` |

## **3. DNS Configuration**

The following DNS settings are enabled in the Enterprise-VPC.

| Setting | Status |
|---|---|
| DNS Resolution | Enabled |
| DNS Hostnames | Enabled |

## **4. DNS Resolution**

DNS Resolution allows resources inside a VPC to use the Amazon-provided DNS server to resolve domain names.

**Configuration:** Enabled

**Purpose:**

- Allows DNS queries from resources inside the VPC.
- Helps resolve domain names into IP addresses.
- Supports communication using DNS names.

## **5. DNS Hostnames**

DNS Hostnames allows AWS to assign DNS hostnames to instances that have the required IP addressing configuration.

**Configuration:** Enabled

**Purpose:**

- Supports DNS hostnames for eligible EC2 instances.
- Makes it easier to identify and access resources using DNS names.
- Supports AWS service communication that relies on DNS.

## **6. Importance of DNS in This Project**

DNS settings support the networking infrastructure of the Enterprise-VPC.

They are useful for:

- Resolving AWS resource DNS names.
- Accessing application services using domain names.
- Supporting communication between infrastructure components.
- Resolving service endpoints where DNS is used.

## **7. Troubleshooting Scenarios**

### **Scenario 1: DNS Name Is Not Resolving**

Possible causes:

- DNS Resolution is disabled.
- Incorrect DNS name.
- DNS configuration issue.
- Network connectivity problem.

### **Scenario 2: EC2 DNS Hostname Is Not Available**

Possible causes:

- DNS Hostnames is disabled.
- Instance does not have the required IP addressing configuration.
- Incorrect instance or VPC configuration.

### **Troubleshooting Commands**

Check DNS resolution:

```bash
nslookup example.com
```

Check DNS using:

```bash
dig example.com
```

Check hostname:

```bash
hostname
```

## **8. Security and Design Considerations**

- Keep DNS Resolution enabled when required by the application architecture.
- Enable DNS Hostnames for resources that require DNS hostnames.
- Verify DNS settings when troubleshooting connectivity.
- Use appropriate network security rules alongside DNS configuration.

## **9. Conclusion**

DNS Resolution and DNS Hostnames are important VPC configuration features.

In this project, both settings are enabled in the Enterprise-VPC to support DNS-based resource identification and name resolution.

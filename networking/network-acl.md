# **AWS Network ACL Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

A Network Access Control List (Network ACL) is a network-level security layer in Amazon VPC.

It controls inbound and outbound traffic at the subnet level using Allow and Deny rules.

In this project, the default Network ACL is used to manage traffic for the Enterprise-VPC subnets.

## **2. Network ACL Configuration**

| Property | Value |
|---|---|
| Network ACL ID | `acl-066aafb2efe568732` |
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| AWS Region | `ap-south-1` |
| Network ACL Type | Default |
| Associated Subnets | 6 |

## **3. Inbound Rules**

Inbound rules control incoming traffic reaching the associated subnets.

### **Configured Inbound Rules**

| Rule Number | Type | Protocol | Port Range | Source | Action |
|---|---|---|---|---|---|
| 100 | All traffic | All | All | `0.0.0.0/0` | Allow |
| * | All traffic | All | All | `0.0.0.0/0` | Deny |

### **Inbound Rule Explanation**

- Rule 100 allows all inbound IPv4 traffic.
- The default `*` rule denies traffic that does not match any previous rule.
- Lower rule numbers are evaluated before higher rule numbers.

## **4. Outbound Rules**

Outbound rules control traffic leaving the associated subnets.

### **Configured Outbound Rules**

| Rule Number | Type | Protocol | Port Range | Destination | Action |
|---|---|---|---|---|---|
| 100 | All traffic | All | All | `0.0.0.0/0` | Allow |
| * | All traffic | All | All | `0.0.0.0/0` | Deny |

### **Outbound Rule Explanation**

- Rule 100 allows all outbound IPv4 traffic.
- The default `*` rule denies traffic that does not match any previous rule.
- Outbound rules control traffic leaving the associated subnets.

## **5. Network ACL Working**

Network ACLs filter traffic at the subnet level.

In this project:

1. Network traffic enters or leaves an associated subnet.
2. The Network ACL evaluates the applicable inbound or outbound rules.
3. Rule 100 allows all IPv4 traffic.
4. Traffic not matching an earlier rule is denied by the default rule.
5. Security Groups provide an additional layer of resource-level traffic control.

## **6. Network ACL and Security Groups**

| Network ACL | Security Group |
|---|---|
| Works at subnet level. | Works at resource level. |
| Supports Allow and Deny rules. | Supports Allow rules only. |
| Stateless. | Stateful. |
| Uses rule numbers. | Does not use rule numbers. |
| Evaluates inbound and outbound traffic separately. | Automatically allows response traffic for permitted connections. |

## **7. Subnet Associations**

The default Network ACL is associated with six subnets in the Enterprise-VPC.

| Property | Value |
|---|---|
| Network ACL | `acl-066aafb2efe568732` |
| VPC | Enterprise-VPC |
| Associated Subnets | 6 |
| Default Network ACL | Yes |

The Network ACL applies its inbound and outbound rules to traffic entering and leaving its associated subnets.

## **8. Security Considerations**

The current default Network ACL allows all inbound and outbound IPv4 traffic through rule 100.

Security considerations:

- Review Network ACL rules regularly.
- Avoid allowing unnecessary network traffic.
- Use specific CIDR ranges when subnet-level restrictions are required.
- Use Security Groups to control access to individual AWS resources.
- Review subnet associations before modifying Network ACL rules.
- Test connectivity after making rule changes.

## **9. Troubleshooting Scenarios**

### **Scenario 1: Application Cannot Receive Network Traffic**

Possible causes:

- Network ACL inbound rules are blocking traffic.
- Security Group inbound rules are incorrect.
- Route table configuration is incorrect.
- Network connectivity is unavailable.

### **Scenario 2: Application Cannot Send Outbound Traffic**

Possible causes:

- Network ACL outbound rules are blocking traffic.
- Security Group outbound rules are incorrect.
- NAT Gateway or Internet Gateway routing is incorrect.
- Destination service is unavailable.

### **Scenario 3: Application Connection Is Not Working**

Troubleshooting steps:

1. Check Network ACL inbound rules.
2. Check Network ACL outbound rules.
3. Verify Security Group configurations.
4. Review route table associations.
5. Check gateway connectivity.
6. Test the connection again.

## **10. Limitations and Future Improvements**

Possible improvements include:

- Implementing more restrictive Network ACL rules.
- Allowing only required network ports and CIDR ranges.
- Reviewing subnet-level traffic requirements.
- Testing inbound and outbound connectivity after rule changes.
- Maintaining proper documentation of Network ACL changes.

## **11. Conclusion**

The default Network ACL provides subnet-level traffic filtering for the Enterprise-VPC.

In this project, inbound and outbound rule 100 allow all IPv4 traffic, while the default rule denies traffic that does not match previous rules.

Security Groups provide additional resource-level access control to protect application servers, databases, and shared storage.

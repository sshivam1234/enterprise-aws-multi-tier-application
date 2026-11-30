# **AWS Network ACL Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

A Network Access Control List (Network ACL) is a security layer that controls inbound and outbound traffic at the subnet level in an Amazon VPC.

It acts as a virtual firewall for controlling network traffic entering and leaving associated subnets.

In this project, the default Network ACL of `Enterprise-VPC` was used.

## **2. Network ACL Configuration**

| **Property** | **Configuration** |
|---|---|
| Network ACL ID | `acl-066aafb2efe568732` |
| VPC Name | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Default Network ACL | Yes |
| Associated Subnets | 6 |
| AWS Region | Mumbai (`ap-south-1`) |

## **3. Inbound Rules**

Inbound rules control traffic entering the associated subnets.

The following rules were observed:

| **Rule Number** | **Type** | **Protocol** | **Port Range** | **Source** | **Action** |
|---|---|---|---|---|---|
| 100 | All Traffic | All | All | `0.0.0.0/0` | Allow |
| * | All Traffic | All | All | `0.0.0.0/0` | Deny |

### **Explanation**

- Rule 100 allows all inbound traffic.
- The `*` rule is the default deny rule.
- Rules are evaluated in ascending rule-number order.
- The first matching rule determines the action.

## **4. Outbound Rules**

Outbound rules control traffic leaving the associated subnets.

The following rules were observed:

| **Rule Number** | **Type** | **Protocol** | **Port Range** | **Destination** | **Action** |
|---|---|---|---|---|---|
| 100 | All Traffic | All | All | `0.0.0.0/0` | Allow |
| * | All Traffic | All | All | `0.0.0.0/0` | Deny |

### **Explanation**

- Rule 100 allows all outbound traffic.
- The `*` rule is the default deny rule.
- Rules are evaluated in ascending order.
- The first matching rule determines the action.

## **5. NACL Working**

A Network ACL evaluates traffic entering or leaving a subnet.

### **Inbound Traffic**

1. A network request enters the subnet.
2. The Network ACL checks its inbound rules.
3. Rules are evaluated in ascending order.
4. The first matching rule allows or denies the traffic.

### **Outbound Traffic**

1. A resource sends traffic outside the subnet.
2. The Network ACL checks its outbound rules.
3. Rules are evaluated in ascending order.
4. The first matching rule determines whether traffic is allowed or denied.

## **6. Stateful vs Stateless**

Network ACLs are stateless.

This means inbound and outbound traffic are evaluated independently.

For example, if an inbound request is allowed, the response traffic must also be permitted by the applicable outbound rules.

Security Groups are stateful, so return traffic for an allowed connection is automatically permitted.

## **7. Network ACL vs Security Group**

| **Feature** | **Network ACL** | **Security Group** |
|---|---|---|
| Level | Subnet level | Resource level |
| State | Stateless | Stateful |
| Rules | Allow and Deny | Allow only |
| Rule Evaluation | Number order | All rules are evaluated |
| Return Traffic | Must be separately allowed | Automatically allowed |
| Association | Associated with subnets | Associated with resources |

## **8. Network ACL Association**

A Network ACL is associated with one or more subnets.

In this project, the default Network ACL was associated with six subnets in `Enterprise-VPC`.

Each subnet is associated with one Network ACL at a time.

The default Network ACL was retained with its observed default rules.

## **9. Troubleshooting Scenarios**

### **Scenario 1: Application Cannot Communicate with ALB**

**Possible Causes:**

- Network ACL rules are blocking traffic.
- Security Group rules are incorrect.
- Application service is not running.
- Incorrect routing configuration.

**Solution:**

Review the applicable Network ACL, Security Groups, route tables, and application service.

### **Scenario 2: EC2 Cannot Connect to RDS**

**Possible Causes:**

- MySQL port 3306 is blocked.
- RDS Security Group does not allow application traffic.
- Network ACL rules are blocking traffic.
- Incorrect database endpoint.

**Solution:**

Verify the RDS Security Group and applicable inbound and outbound NACL rules.

### **Scenario 3: EFS Mount Fails**

**Possible Causes:**

- NFS port 2049 is blocked.
- EFS Security Group rules are incorrect.
- Network ACL rules are blocking traffic.
- EFS mount target is unavailable.

**Solution:**

Check NACL rules, EFS-SG, and network connectivity.

## **10. Security Best Practices**

- Follow the principle of least privilege.
- Allow only required inbound and outbound traffic.
- Review NACL rules regularly.
- Avoid unnecessary unrestricted rules.
- Remember that NACLs are stateless.
- Configure return traffic rules where required.
- Use Security Groups for additional resource-level protection.

## **11. Limitations and Future Improvements**

The current default Network ACL allows all inbound and outbound traffic through rule 100.

Possible improvements include:

- Creating custom Network ACLs.
- Restricting traffic to required protocols and ports.
- Reviewing subnet-level network access.
- Testing inbound and outbound restrictions.
- Documenting changes to network security rules.

## **12. Conclusion**

Network ACLs provide subnet-level traffic filtering in AWS VPC.

In this project, the default Network ACL of `Enterprise-VPC` was used with an allow-all rule for inbound and outbound traffic.

This implementation demonstrates Network ACL configuration, stateless traffic filtering, rule evaluation, and the difference between Network ACLs and Security Groups.

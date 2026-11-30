# **AWS Application Load Balancer – Enterprise Multi-Tier Application**

## **1. Overview**

An Application Load Balancer (ALB) is an AWS load balancing service that distributes incoming HTTP and HTTPS traffic across multiple targets.

In this project, an internet-facing Application Load Balancer named `Enterprise-ALB` is configured to receive HTTP requests and forward them to application EC2 instances through a Target Group.

It helps distribute application traffic and performs health checks to identify healthy targets.

## **2. Application Load Balancer Configuration**

### **ALB Details**

| Property | Value |
|---|---|
| Load Balancer Name | Enterprise-ALB |
| Load Balancer Type | Application |
| Scheme | Internet-facing |
| Status | Active |
| IP Address Type | IPv4 |
| AWS Region | `ap-south-1` |
| VPC | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Availability Zones | `ap-south-1a`, `ap-south-1b` |
| Security Group | ALB-SG |

### **DNS Name**

`Enterprise-ALB-8664945.ap-south-1.elb.amazonaws.com`

The DNS name can be used to access the Application Load Balancer from a web browser or HTTP client.

## **3. Network Configuration**

The Application Load Balancer is deployed across two public subnets.

| Subnet | CIDR | Availability Zone |
|---|---|---|
| Public-Web-1 | `10.0.1.0/24` | `ap-south-1a` |
| Public-Web-2 | `10.0.4.0/24` | `ap-south-1b` |

The public subnets provide network connectivity for the internet-facing Load Balancer.

## **4. Listener Configuration**

A Listener checks incoming connection requests on a configured protocol and port.

### **Configured Listener**

| Property | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Default Action | Forward to Target Group |
| Target Group | Enterprise-App-TG |
| Forwarding Weight | 100% |
| Target Group Stickiness | Off |

### **Working**

1. The ALB receives incoming HTTP requests on port 80.
2. The Listener evaluates the incoming request.
3. The default action forwards the request to `Enterprise-App-TG`.
4. The Target Group routes the request to registered application instances.

## **5. Target Group Configuration**

A Target Group defines the destinations to which the Load Balancer forwards requests.

### **Target Group Details**

| Property | Value |
|---|---|
| Target Group Name | Enterprise-App-TG |
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| Protocol Version | HTTP1 |
| IP Address Type | IPv4 |
| VPC | Enterprise-VPC |
| Associated Load Balancer | Enterprise-ALB |

### **Registered Targets**

After resolving the Security Group configuration issue, the Target Group showed:

| Property | Value |
|---|---:|
| Total Targets | 2 |
| Healthy Targets | 2 |
| Unhealthy Targets | 0 |
| Initial Targets | 0 |
| Draining Targets | 0 |

Both targets were healthy at the time of the final verification screenshot.

## **6. Health Check Configuration**

The Target Group uses health checks to determine whether registered application instances can receive traffic.

### **Health Check Settings**

| Property | Value |
|---|---|
| Protocol | HTTP |
| Path | `/` |
| Port | Traffic Port |
| Healthy Threshold | 5 consecutive successes |
| Unhealthy Threshold | 2 consecutive failures |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success Codes | `200` |

### **Health Check Working**

1. ALB sends an HTTP request to the registered target.
2. The request is sent to the configured health check path `/`.
3. The application server processes the request.
4. The target must return an HTTP `200` response.
5. ALB uses consecutive successful or failed checks to determine target health.

## **7. Security Group Configuration**

The Load Balancer uses `ALB-SG`.

### **Required Traffic Flow**

| Resource | Protocol | Port | Source |
|---|---|---:|---|
| Application Load Balancer | HTTP | 80 | Internet (`0.0.0.0/0`) |
| Application Server | HTTP | 80 | ALB-SG |

The application server Security Group must allow HTTP traffic from the ALB Security Group.

This ensures that the Load Balancer can communicate with the private application instances.

## **8. Application Traffic Flow**

The project follows this traffic flow:

1. A user sends an HTTP request from the internet.
2. The request reaches `Enterprise-ALB`.
3. The ALB Listener receives traffic on port 80.
4. The Listener forwards the request to `Enterprise-App-TG`.
5. The Target Group selects a healthy registered instance.
6. The application instance processes the request.
7. The response is returned to the user through the Load Balancer.

## **9. Real Troubleshooting Scenario – Unhealthy Targets**

During project testing, the Target Group initially showed unhealthy targets.

### **Problem**

The registered targets displayed:

- Total Targets: 3
- Healthy: 0
- Unhealthy: 2
- Draining: 1
- Health Status Details: Request timed out

### **Investigation**

First, checked the application server:

```bash
sudo systemctl status httpd
```

Apache was not installed.

Then checked Nginx:

```bash
sudo systemctl status nginx
```

Nginx was running successfully.

Checked port 80:

```bash
sudo ss -tlnp | grep :80
```

Nginx was listening on port 80.

Tested the local HTTP response:

```bash
curl -I http://localhost/
```

The server returned:

```text
HTTP/1.1 200 OK
```

### **Root Cause**

The application server Security Group allowed HTTP traffic from `Bastion-SG` instead of `ALB-SG`.

Therefore, the Application Load Balancer could not access the application server on port 80.

### **Solution**

Updated the inbound rules of `Private-App-SG`.

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

The SSH rule was retained for Bastion Host administration.

### **Final Result**

After updating the Security Group:

| Property | Before | After |
|---|---:|---:|
| Healthy Targets | 0 | 2 |
| Unhealthy Targets | 2 | 0 |
| Total Registered Targets | 3 | 2 |

Both registered targets became healthy.

This troubleshooting exercise demonstrated the importance of correct Security Group configuration between an Application Load Balancer and private EC2 instances.

## **10. Testing and Verification**

The following checks were performed during troubleshooting:

### **Check Nginx Service**

```bash
sudo systemctl status nginx
```

### **Check Port 80**

```bash
sudo ss -tlnp | grep :80
```

### **Check Local HTTP Response**

```bash
curl -I http://localhost/
```

### **Access ALB DNS**

Open the Load Balancer DNS name in a web browser:

```text
http://Enterprise-ALB-8664945.ap-south-1.elb.amazonaws.com
```

The final application response should be verified using the actual application content served by the registered instances.

## **11. Troubleshooting Scenarios**

### **Scenario 1: Targets Are Unhealthy**

Possible causes:

- Nginx or application service is stopped.
- Port 80 is not listening.
- ALB Security Group is not allowed in the application Security Group.
- Health check path is incorrect.
- Application does not return the expected success code.

### **Scenario 2: ALB DNS Is Not Accessible**

Possible causes:

- Load Balancer is not active.
- Incorrect Listener configuration.
- ALB Security Group blocks inbound traffic.
- Public subnet routing is incorrect.

### **Scenario 3: Target Group Has No Healthy Targets**

Possible causes:

- No registered targets.
- Application service is unavailable.
- Health checks are failing.
- Security Group rules are incorrect.
- Network connectivity is blocked.

## **12. Security Best Practices**

- Use HTTPS with an appropriate TLS certificate for production applications.
- Allow inbound traffic only on required ports.
- Allow application traffic from the ALB Security Group.
- Keep application servers in private subnets.
- Monitor target health.
- Review Listener and Target Group configurations regularly.
- Avoid exposing private application instances directly to the internet.

## **13. Limitations and Future Improvements**

Possible improvements include:

- Configuring HTTPS on port 443.
- Adding an SSL/TLS certificate through AWS Certificate Manager.
- Implementing HTTP-to-HTTPS redirection.
- Improving application-level health checks.
- Reviewing target distribution across Availability Zones.
- Monitoring ALB request count, latency, and target response time.
- Implementing custom domain name configuration.

## **14. Conclusion**

The Enterprise Multi-Tier Application uses an internet-facing Application Load Balancer to receive HTTP requests and forward them to private application instances.

The project demonstrates Listener configuration, Target Groups, health checks, Security Group integration, and practical troubleshooting.

After correcting the application Security Group rule, both registered targets became healthy, confirming successful connectivity between the Load Balancer and application instances.

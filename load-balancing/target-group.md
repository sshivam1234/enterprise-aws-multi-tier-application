# **AWS Target Group Configuration – Enterprise Multi-Tier Application**

## **1. Overview**

An AWS Target Group is used to group registered resources that receive traffic from a Load Balancer.

In this project, a Target Group named `Enterprise-App-TG` is configured with the Application Load Balancer `Enterprise-ALB`.

It forwards incoming HTTP requests to registered application EC2 instances and performs health checks to monitor their availability.

## **2. Target Group Configuration**

| **Property** | **Value** |
|---|---|
| Target Group Name | Enterprise-App-TG |
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| Protocol Version | HTTP1 |
| IP Address Type | IPv4 |
| VPC | Enterprise-VPC |
| VPC ID | `vpc-0ef30dbf93e6931e4` |
| Load Balancer | Enterprise-ALB |

## **3. Target Type**

The Target Group uses the Instance target type.

This means the Load Balancer forwards requests to registered EC2 instances using their private IP addresses.

### **Purpose**

- Registers application EC2 instances.
- Distributes incoming requests across healthy targets.
- Supports health monitoring.
- Allows instances to be registered and deregistered.

## **4. Protocol and Port Configuration**

| **Configuration** | **Value** |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Protocol Version | HTTP1 |

The Target Group forwards HTTP traffic to application instances on port 80, where the Nginx web server is running.

## **5. Registered Targets**

The Target Group uses EC2 instances as its registered targets.

During the final verification, the Target Group displayed:

| **Target Health** | **Count** |
|---|---:|
| Total Targets | 2 |
| Healthy | 2 |
| Unhealthy | 0 |
| Initial | 0 |
| Draining | 0 |

Both registered targets were healthy in the final AWS Console screenshot.

## **6. Health Check Configuration**

Health checks are used to determine whether registered targets are able to receive application traffic.

### **Configured Health Check Settings**

| **Property** | **Value** |
|---|---|
| Protocol | HTTP |
| Health Check Path | `/` |
| Port | Traffic Port |
| Healthy Threshold | 5 |
| Unhealthy Threshold | 2 |
| Timeout | 5 seconds |
| Interval | 30 seconds |
| Success Codes | `200` |

### **Health Check Working**

1. The Load Balancer sends an HTTP request to the registered target.
2. The request uses the configured health check path `/`.
3. The application server processes the request.
4. The server returns an HTTP response.
5. The Target Group evaluates the response against the configured success code.
6. Consecutive successful or failed checks determine the target health status.

## **7. Application Server Configuration**

The application server uses Nginx to serve HTTP requests.

### **Nginx Verification Commands**

Check Nginx service:

```bash
sudo systemctl status nginx
```

Check whether port 80 is listening:

```bash
sudo ss -tlnp | grep :80
```

Check the local HTTP response:

```bash
curl -I http://localhost/
```

During troubleshooting, the application server returned:

```text
HTTP/1.1 200 OK
Server: nginx
```

This confirmed that Nginx was running and responding successfully to local HTTP requests.

## **8. Security Group Integration**

The Target Group requires network connectivity between the Application Load Balancer and application EC2 instances.

### **Required Security Group Rules**

| **Resource** | **Type** | **Port** | **Source** |
|---|---|---|---|
| ALB-SG | HTTP | 80 | `0.0.0.0/0` |
| Private-App-SG | HTTP | 80 | ALB-SG |

The application Security Group allows HTTP traffic from the ALB Security Group.

SSH access from Bastion-SG is maintained separately on port 22.

## **9. Target Group Traffic Flow**

The project follows this traffic flow:

1. A user sends an HTTP request.
2. `Enterprise-ALB` receives the request on port 80.
3. The ALB Listener forwards the request to `Enterprise-App-TG`.
4. The Target Group selects a healthy registered EC2 instance.
5. The application instance receives the request through port 80.
6. Nginx processes the HTTP request.
7. The response returns through the Load Balancer to the user.

## **10. Real Troubleshooting Scenario – Unhealthy Targets**

During project testing, the Target Group initially displayed unhealthy targets.

### **Initial Problem**

| **Property** | **Initial Status** |
|---|---:|
| Total Targets | 3 |
| Healthy | 0 |
| Unhealthy | 2 |
| Draining | 1 |

The health status details showed `Request timed out`.

### **Investigation**

First, checked whether Apache was installed:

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

The server returned `HTTP/1.1 200 OK`.

### **Root Cause**

The `Private-App-SG` Security Group allowed HTTP traffic from `Bastion-SG`, but the Application Load Balancer's Security Group was not allowed on port 80.

Therefore, the ALB could not reach the application server.

### **Solution**

Updated the inbound rules of `Private-App-SG`.

| **Type** | **Port** | **Source** |
|---|---:|---|
| SSH | 22 | Bastion-SG |
| HTTP | 80 | ALB-SG |

The SSH rule was retained for Bastion Host administration.

### **Final Result**

After updating the Security Group:

| **Property** | **Before** | **After** |
|---|---:|---:|
| Healthy Targets | 0 | 2 |
| Unhealthy Targets | 2 | 0 |
| Total Registered Targets | 3 | 2 |

Both registered targets became healthy.

This troubleshooting exercise demonstrated the importance of correct Security Group configuration between an Application Load Balancer and private EC2 instances.

## **11. Testing and Verification**

The following commands were used during troubleshooting.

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

### **Verify Target Health**

Open the AWS Console:

1. Navigate to EC2.
2. Select Target Groups.
3. Open `Enterprise-App-TG`.
4. Select the Targets tab.
5. Check the health status of registered instances.

The final verification showed two healthy targets and zero unhealthy targets.

## **12. Troubleshooting Scenarios**

### **Scenario 1: Targets Are Unhealthy**

Possible causes:

- Nginx or application service is stopped.
- Port 80 is not listening.
- ALB Security Group is not allowed in the application Security Group.
- Health check path is incorrect.
- Application does not return the expected success code.

### **Scenario 2: Target Group Has No Registered Targets**

Possible causes:

- EC2 instances have not been registered.
- Incorrect target type was selected.
- Instances were deregistered.
- Target registration is incomplete.

### **Scenario 3: Target Group Has No Healthy Targets**

Possible causes:

- Application service is unavailable.
- Health checks are failing.
- Security Group rules are incorrect.
- Network connectivity is blocked.
- Application is not responding on the configured port.

## **13. Security Best Practices**

- Allow application traffic only from the ALB Security Group.
- Keep application servers in private subnets.
- Allow only required ports.
- Monitor target health regularly.
- Use HTTPS for production applications.
- Review health check configuration regularly.
- Avoid exposing private application instances directly to the internet.

## **14. Limitations and Future Improvements**

Possible improvements include:

- Configuring HTTPS with AWS Certificate Manager.
- Implementing application-specific health check paths.
- Reviewing target distribution across Availability Zones.
- Monitoring target response time and health.
- Testing automatic target registration and deregistration through Auto Scaling.

## **15. Conclusion**

The `Enterprise-App-TG` Target Group connects the Application Load Balancer with private application EC2 instances.

The project demonstrates target registration, HTTP protocol configuration, health checks, Security Group integration, and practical troubleshooting.

After correcting the application Security Group rule, both registered targets became healthy, confirming successful connectivity between the Load Balancer and application instances.

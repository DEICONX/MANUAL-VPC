# AWS VPC with Variable-Size Subnets using Terraform

## Objective
Design and deploy a highly complex AWS VPC architecture using **Terraform**, where each subnet has a different size based on required IP capacity. This setup simulates a production-grade environment supporting both public-facing and private resources.

---

##  Architecture Overview
- **VPC Name:** `asymmetric-vpc`
- **CIDR Block:** `10.0.0.0/16`
- **DNS Settings:** Enabled DNS resolution and DNS hostnames
- **Subnets:** 6 subnets with varying CIDR sizes for different workloads
- **Internet Gateway:** `asym-igw`
- **Route Tables:** Dedicated route table per subnet

---

## Subnet Design
| Subnet Name       | Type    | Required IPs | CIDR Size | Notes |
|-------------------|---------|-------------|-----------|-------|
| Public Subnet A   | Public  | ~256        | /24       | Auto-assign public IP |
| Public Subnet B   | Public  | ~4,096      | /20       | Auto-assign public IP |
| Public Subnet C   | Public  | ~8,192      | /19       | Auto-assign public IP |
| Private Subnet A  | Private | ~1,024      | /22       | No public IP |
| Private Subnet B  | Private | ~512        | /23       | No public IP |
| Private Subnet C  | Private | ~8,192      | /19       | No public IP |

---

## 🛠 Step-by-Step Implementation

### 1. Create VPC

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154123.png)

------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154202.png)

------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154219.png)

-------

### 2.Internet Gateway

Create a internet gateway

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154242.png)

-----------------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154304.png)

----------------------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154314.png)

Attach the IGW to VPC

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154327.png)

-----

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154339.png)

-------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154352.png)

------

# CIDR CALCULATIONS:

Here are the cidr calculations assigned as per the requirements 

1.  10.0.0.0/24

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154502.png)

-----

2.  10.0.16.0/20

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154532.png)

------

3.  10.0.32.0/19

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154600.png)

-------------

4.  10.0.64.0/22

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154632.png)

-------------

5. 10.0.68.0/23

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154651.png)

-----------------

6.  10.0.96.0/19

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 154725.png)

--------------

### 3. Create Subnets

Assign CIDR blocks based on IP capacity and distribute across multiple AZs.
Example for Public Subnet 01:

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 155152.png)

------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 155209.png)

------------------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 155220.png)

------

Repeat similarly for other subnets in different availability zones.

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 155949.png)

--------------------

### 5. Route Tables
Create 6 Route tables 3 for public and 3 for private

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160048.png)

------

Repeat same process to create remaining route tables

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160239.png)

--------

Now lets route igw to public subnets to do that 
Edit routes and add your ip address and igw you want to assign

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160303.png)

--------------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160321.png)

------

Associate Subnet

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160337.png)

-----------

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160347.png)

---------------

For private route tables Just associate private subnets and leave routes as default that is local

![](C:\Users\jagan\OneDrive\Pictures\Screenshots\Screenshot 2025-12-09 160546.png)




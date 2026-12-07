# AWS VPC Peering & Bastion Host Connectivity Lab

This repository documents the architecture, CIDR planning, route table configuration, and Before/After connectivity verification for connecting two isolated AWS VPCs via **VPC Peering**.

## 1. Architecture Diagram

```mermaid
flowchart LR
    Admin[Admin SSH] -->|Port 22| IGW[IGW-A]
    subgraph VPC_A[VPC-A: 10.0.0.0/16]
        IGW --> Bastion[Bastion Host\nPublic-Subnet-A: 10.0.1.0/24]
    end
    subgraph VPC_B[VPC-B: 10.1.0.0/16]
        PrivateEC2[Private Target EC2\nPrivate-Subnet-B: 10.1.2.0/24]
    end
    Bastion <-->|VPC Peering: pcx-ab\n10.1.0.0/16 <-> 10.0.0.0/16| PrivateEC2
```

## 2. Non-Overlapping CIDR & Subnet Plan

| Resource | Name | CIDR Block | Route Table & Access |
| :--- | :--- | :--- | :--- |
| **VPC-A** | `VPC-A` | `10.0.0.0/16` | Source / Bastion VPC |
| Subnet | `Public-Subnet-A` | `10.0.1.0/24` | `Public-RT-A` (`0.0.0.0/0` -> `IGW-A`) |
| Subnet | `Private-Subnet-A` | `10.0.2.0/24` | `Private-RT-A` (Local + Peering) |
| **VPC-B** | `VPC-B` | `10.1.0.0/16` | Target / Private VPC |
| Subnet | `Public-Subnet-B` | `10.1.1.0/24` | `Public-RT-B` |
| Subnet | `Private-Subnet-B` | `10.1.2.0/24` | `Private-RT-B` (No IGW, Peering route added) |

## 3. Route Table Configuration

* **Public-RT-A:**
  * `10.0.0.0/16` -> `local`
  * `0.0.0.0/0` -> `igw-a`
  * `10.1.0.0/16` -> `pcx-ab` *(Added after peering)*
* **Private-RT-B:**
  * `10.1.0.0/16` -> `local`
  * `10.0.0.0/16` -> `pcx-ab` *(Added after peering)*

## 4. Before & After Connectivity Verification

### Before Peering (Expected Failure)
```bash
ssh -i vpc-lab-key.pem ec2-user@<BASTION_PUBLIC_IP>
ping -c 4 10.1.2.15
# Output: 4 packets transmitted, 0 received, 100% packet loss (Request timeout)
```

### After Peering (Expected Success)
```bash
ping -c 4 10.1.2.15
# Output: 4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

## 5. Infrastructure Code
* See [`infra/main.tf`](infra/main.tf) for the full Infrastructure-as-Code definition of VPCs, subnets, route tables, security groups, bastion host, and VPC peering.

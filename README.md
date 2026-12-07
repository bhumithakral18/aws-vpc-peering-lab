# aws-vpc-peering-lab
## Architecture Diagram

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

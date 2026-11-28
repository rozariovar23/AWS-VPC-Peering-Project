# AWS VPC Peering Project -- Architecture

## 1. Project Overview

This project demonstrates private network communication between two
Amazon Virtual Private Clouds (VPCs) using **VPC Peering**. A Bastion
Host in VPC A provides SSH access to private EC2 instances in both VPCs.

The application instances do not require public IPv4 addresses.
Communication between the VPCs uses private IP addresses through the
peering connection.

## 2. Architecture Diagram

``` mermaid
flowchart TB
    Internet((Internet))
    User[Administrator<br/>Windows PowerShell]

    subgraph VPC_A["VPC A – ewb-vpc-a<br/>CIDR: 10.10.0.0/16"]
        IGW["Internet Gateway<br/>ewb-igw-a"]
        subgraph PUB["Public subnet – ewb-a-public<br/>10.10.1.0/24"]
            Bastion["Bastion Host<br/>ewb-bastion<br/>10.10.1.10<br/>Public IPv4 enabled"]
        end
        subgraph PRIV_A["Private subnet – ewb-a-private<br/>10.10.2.0/24"]
            AppA["App-A<br/>ewb-app-a<br/>10.10.2.10<br/>No public IPv4"]
        end
    end

    subgraph PEER["VPC Peering – ewb-peering-a-b<br/>Status: Active"]
    end

    subgraph VPC_B["VPC B – ewb-vpc-b<br/>CIDR: 10.20.0.0/16"]
        subgraph PRIV_B["Private subnet – ewb-b-private<br/>10.20.1.0/24"]
            AppB["App-B<br/>ewb-app-b<br/>10.20.1.10<br/>No public IPv4"]
        end
    end

    User -->|SSH to Bastion| Internet
    Internet --> IGW
    IGW --> Bastion
    Bastion -->|SSH / ProxyJump| AppA
    Bastion -->|SSH / ProxyJump via peering| PEER
    PEER --> AppB
    AppA <-->|Private traffic through peering| PEER
    PEER <-->|Private traffic| AppB
```

## 3. AWS Resource Plan

  Resource           Name                Configuration
  ------------------ ------------------- -----------------------------------
  VPC A              `ewb-vpc-a`         `10.10.0.0/16`
  VPC B              `ewb-vpc-b`         `10.20.0.0/16`
  Public subnet      `ewb-a-public`      `10.10.1.0/24`
  Private subnet A   `ewb-a-private`     `10.10.2.0/24`
  Private subnet B   `ewb-b-private`     `10.20.1.0/24`
  Internet Gateway   `ewb-igw-a`         Attached to VPC A
  VPC Peering        `ewb-peering-a-b`   Active
  Bastion EC2        `ewb-bastion`       `10.10.1.10`, public IPv4 enabled
  App EC2 A          `ewb-app-a`         `10.10.2.10`, private only
  App EC2 B          `ewb-app-b`         `10.20.1.10`, private only

## 4. Network and Routing Design

The VPC CIDR blocks do not overlap, allowing them to be connected using
VPC Peering.

### Route tables

  -----------------------------------------------------------------------
  Route table             Associated subnet       Required routes
  ----------------------- ----------------------- -----------------------
  `ewb-rt-public-a`       `ewb-a-public`          `10.10.0.0/16` local;
                                                  `0.0.0.0/0` to Internet
                                                  Gateway; `10.20.0.0/16`
                                                  to peering

  `ewb-rt-private-a`      `ewb-a-private`         `10.10.0.0/16` local;
                                                  `10.20.0.0/16` to
                                                  peering

  `ewb-rt-private-b`      `ewb-b-private`         `10.20.0.0/16` local;
                                                  `10.10.0.0/16` to
                                                  peering
  -----------------------------------------------------------------------

The VPC peering routes provide private connectivity between the two VPC
CIDR blocks. The public subnet's default route sends internet-bound
traffic to the Internet Gateway.

## 5. Security Design

Security groups are stateful virtual firewalls attached to the EC2
instances.

  -----------------------------------------------------------------------
  Security group          Instance                Intended inbound access
  ----------------------- ----------------------- -----------------------
  `ewb-sg-bastion`        Bastion                 SSH (TCP 22) from the
                                                  administrator's current
                                                  public IP using `/32`

  `ewb-sg-app-a`          App-A                   SSH (TCP 22) from
                                                  Bastion private IP
                                                  `10.10.1.10/32`; ICMP
                                                  Echo Request from App-B
                                                  `10.20.1.10/32`

  `ewb-sg-app-b`          App-B                   SSH (TCP 22) from
                                                  Bastion private IP
                                                  `10.10.1.10/32`; ICMP
                                                  Echo Request from App-A
                                                  `10.10.2.10/32`
  -----------------------------------------------------------------------

Outbound rules should be limited to what the lab requires. Review the
actual security group rules in the AWS Console before publishing this
document.

## 6. Connection Flows

### Administrator to private EC2 instances

1.  The administrator connects from Windows PowerShell to the Bastion
    Host using SSH.
2.  SSH ProxyJump uses the Bastion Host as the jump server.
3.  The Bastion Host connects to App-A or App-B over their private IP
    addresses.
4.  App-A and App-B remain without public IPv4 addresses.

### App-A to App-B

`10.10.2.10` → VPC A private route table → VPC Peering → VPC B private
route table → `10.20.1.10`

### App-B to App-A

`10.20.1.10` → VPC B private route table → VPC Peering → VPC A private
route table → `10.10.2.10`

## 7. Verification Performed

The following checks were completed during the lab:

-   VPC peering connection `ewb-peering-a-b` reached **Active** status.
-   SSH access to App-A through the Bastion Host succeeded.
-   SSH access to App-B through the Bastion Host succeeded.
-   Ping from App-A to App-B (`ping -c 4 10.20.1.10`) succeeded.
-   Ping from App-B to App-A (`ping -c 4 10.10.2.10`) succeeded.

These results demonstrate two-way private IP connectivity between the
application instances.

## 8. Notes and Security Reminders

-   The `.pem` private key must never be committed to GitHub.
-   Do not publish AWS passwords, access keys, secret keys, session
    tokens, or other credentials.
-   Review screenshots and remove account IDs, public IP addresses, and
    other sensitive details before making the repository public.
-   The Bastion Host is the controlled SSH entry point for the private
    instances.
-   VPC Peering is not transitive. This design connects the two VPCs
    directly.
-   AWS resources may incur charges. Stop or delete lab resources when
    they are no longer needed, following the project cleanup procedure.

## 9. Project Outcome

The project establishes a secure, routed connection between two
non-overlapping VPC networks and demonstrates private communication
between EC2 instances using VPC Peering, route tables, security groups,
and a Bastion Host.

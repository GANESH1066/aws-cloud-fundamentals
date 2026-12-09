# Module 2: AWS Compute (EC2)

## 1. Amazon EC2
Virtual servers in the cloud. Fast, flexible, and cost-effective.

## 2. Instance Types
- **General Purpose:** Web servers.
- **Compute Optimized:** Gaming/heavy calculations.
- **Memory Optimized:** Large databases.
- **Storage Optimized:** Data warehousing.

## 3. Amazon Machine Images (AMIs)
Pre-built templates (OS + software) used to launch an instance.

## 4. Interacting with AWS
- **Management Console:** Web GUI.
- **CLI:** Terminal commands.
- **SDK:** Code (Python, Java).

## 5. EC2 Pricing
- **On-Demand:** Pay by the hour/second.
- **Reserved:** 1-3 year commitment discount.
- **Spot:** Bid on unused capacity.

## GRC Perspective
We prefer **CLI/SDK** over the Console because API actions are logged in **AWS CloudTrail**, creating an auditable trail. Since EC2 is *unmanaged*, the customer is responsible for OS updates. Automated monitoring to shut down idle EC2 instances is a critical financial governance control.

# Module 4: AWS Global Infrastructure & High Availability

## 1. AWS Global Infrastructure
- **Regions:** Physical geographic locations around the world.
- **Availability Zones (AZs):** Isolated data centers within a Region. Each has independent power, networking, and connectivity.
- **Edge Locations:** Points of presence for low-latency content delivery (e.g., CloudFront).

## 2. Considerations for Choosing a Region
1.  **Compliance:** Data residency and legal requirements.
2.  **Proximity:** Low latency for users.
3.  **Feature Availability:** Not all services are in all regions.
4.  **Pricing:** Tax laws and operational costs.

## 3. Key Architecture Concepts
- **High Availability:** Operating continuously without failure (achieved by deploying to multiple AZs/Regions).
- **Agility:** Quickly adapting to changing business requirements.
- **Elasticity:** Automatically scaling resources up and down based on demand.

## GRC Perspective
Data sovereignty is a primary GRC concern. Region selection must align with data privacy laws (e.g., GDPR). Deploying across multiple AZs provides the audit evidence needed to prove Business Continuity and Disaster Recovery (BCDR) capabilities.

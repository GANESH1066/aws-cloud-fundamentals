# Module 3: Managed Services, Serverless & Containers

## 1. Unmanaged vs. Managed Services
- **Unmanaged (EC2):** You manage OS, patching, and networking.
- **Managed:** AWS handles infrastructure, scaling, and OS.
- **Fully Managed (Lambda):** No servers to manage at all.

## 2. AWS Lambda
Serverless compute. Runs code in response to events. Auto-scales. Pay only for compute time (milliseconds).

## 3. AWS Container Services
- **Containers (Docker):** Package code and dependencies into one portable unit.
- **Amazon ECS:** Orchestration service for Docker.
  - **ECS with EC2:** You manage the servers.
  - **ECS with Fargate:** Serverless, no servers to manage.
- **Amazon EKS:** Managed Kubernetes service.

## GRC Perspective
By using Managed Services (like Lambda or Fargate), AWS takes on more of the patching and security responsibility. This **reduces the compliance scope** for our company because we have fewer servers to audit. However, IAM roles are still critical to ensure the serverless functions follow the Principle of Least Privilege.

# Technical Specification: High-Reliability Investment Order Microservice

## 1. Overview

This document describes the deployment architecture for a critical microservice responsible for handling investment orders.

Because this service processes financial transactions, the design prioritizes:

- High availability
- Data consistency
- Safe failure handling
- Idempotency
- Auditability
- Observability
- Reliable backup and recovery

The service will support order submission, order validation, order status tracking, and integration with downstream settlement or execution systems.

---

## 2. Design Goals

The main goals of this architecture are:

- Keep the order service available even if one instance or Availability Zone fails.
- Ensure accepted orders are never lost or duplicated.
- Use strong transactional storage for order records.
- Support safe retries using idempotency keys.
- Provide clear monitoring, tracing, and alerting for incidents.
- Allow fast rollback during failed deployments.
- Maintain reliable backups and tested recovery procedures.

---

## 3. Compute Architecture

The service should run as a containerized application on either:

- Amazon ECS Fargate
- Amazon EKS

For a new service, I would recommend **ECS Fargate** unless the company already operates Kubernetes at scale. ECS Fargate reduces operational overhead while still supporting high availability, autoscaling, service discovery, and controlled deployments.

The service should be deployed behind an **Application Load Balancer** across at least two Availability Zones.

### Minimum Production Setup

- 2 to 3 running service replicas
- Multi-AZ placement
- Auto Scaling enabled
- Application Load Balancer in front of the service
- Health checks on `/health`
- Readiness checks on `/ready`
- Blue/green or canary deployment strategy

### Health Check Design

The service should expose two health endpoints:

```text
/health
```

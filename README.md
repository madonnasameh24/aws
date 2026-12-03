# AWS Edge Resilience, DDoS Mitigation & DNS Failover Design

![DEPI](https://img.shields.io/badge/DEPI-Digital%20Egypt%20Pioneers%20Initiative-0F172A?style=flat-square)
![Track](https://img.shields.io/badge/Track-AWS%20Security%20Cloud%20Computing-1D4ED8?style=flat-square)
![Group](https://img.shields.io/badge/Group-CAI5__ISS11__G1%20%7C%20Team%201-047857?style=flat-square)
![Author](https://img.shields.io/badge/Author-Madona%20Sameh%20Saad-0284C7?style=flat-square)

**Parent Project:** Project 2 — *Secure AWS Network Architecture & Hybrid Connectivity*  
**Module:** Week 3 (Part B) — Edge Resilience, DDoS Governance & Route 53 Failover Architecture  
**Contributor:** Madona Sameh Saad

---

## Overview

This repository contains the complete edge resilience architecture, DDoS protection strategy, centralized multi-account security governance policy, Amazon Route 53 Active-Passive failover templates, and CloudFront vs. AWS Global Accelerator engineering analysis for **Team 1 (Group CAI5_ISS11_G1)**.

![End-to-End Edge Security Architecture](diagrams/edge-security-architecture.png)

---

## Key Deliverables

| Category | File | Description |
| :--- | :--- | :--- |
| **DDoS & Governance** | [`docs/ddos-mitigation-plan.md`](docs/ddos-mitigation-plan.md) | Layered DDoS mitigation plan covering AWS Shield Standard, Shield Advanced (enterprise concept), and AWS Firewall Manager |
| **DNS Failover Design** | [`docs/route53-failover-design.md`](docs/route53-failover-design.md) | Active-Passive DNS routing architecture using 30-second HTTPS Health Checks and automated static S3 failover |
| **Trade-Off Analysis** | [`docs/cloudfront-vs-global-accelerator.md`](docs/cloudfront-vs-global-accelerator.md) | Layer-7 vs. Layer-4 comparison justifying CloudFront as primary edge layer and defining Global Accelerator fit |
| **Infrastructure as Code** | [`infrastructure/route53-healthcheck.yaml`](infrastructure/route53-healthcheck.yaml) | CloudFormation template deploying Route 53 HTTPS Health Check, SNS Topic, and CloudWatch Unhealthy Alarm |
| **Governance Policy** | [`infrastructure/firewall-manager-policy-sample.json`](infrastructure/firewall-manager-policy-sample.json) | Sample AWS Firewall Manager policy JSON for enforcing uniform multi-account WAF & Shield baselines |
| **Validation & Testing** | [`tests/verify-dns-failover.sh`](tests/verify-dns-failover.sh) & [`tests/resilience-validation-checklist.md`](tests/resilience-validation-checklist.md) | AWS CLI verification script and structured control validation checklist |
| **Presentation & Notes** | [`presentation/Madona_Phase3_Edge_Resilience_Presentation.pptx`](presentation/Madona_Phase3_Edge_Resilience_Presentation.pptx) | Focused 7-slide defense presentation with embedded diagrams, timed speaker script, and committee Q&A notes |

---

## Repository Structure

```text
DEPI-AWS-Edge-Resilience-DNS-Madona/
├── README.md
├── .gitignore
├── LICENSE
├── diagrams/
│   ├── edge-security-architecture.png
│   ├── route53-failover-workflow.png
│   └── project-roadmap-infographic.png
├── docs/
│   ├── ddos-mitigation-plan.md
│   ├── route53-failover-design.md
│   ├── cloudfront-vs-global-accelerator.md
│   └── presenter-notes-and-qa.md
├── infrastructure/
│   ├── route53-healthcheck.yaml
│   └── firewall-manager-policy-sample.json
├── tests/
│   ├── verify-dns-failover.sh
│   └── resilience-validation-checklist.md
└── presentation/
    └── Madona_Phase3_Edge_Resilience_Presentation.pptx
```

---

## Quick Deployment (Route 53 Health Check & Alarm)

> **Note:** Route 53 Health Check CloudWatch metrics are published exclusively in **`us-east-1`**.

```bash
aws cloudformation deploy \
  --region us-east-1 \
  --stack-name depi-team1-route53-healthcheck \
  --template-file infrastructure/route53-healthcheck.yaml \
  --parameter-overrides \
    PrimaryEndpointFqdn=<your-cloudfront-domain>.cloudfront.net \
    ResourcePath=/index.html \
    AlertEmail=<your-email@example.com>
```

### Cleanup After Testing
```bash
aws cloudformation delete-stack \
  --region us-east-1 \
  --stack-name depi-team1-route53-healthcheck
```

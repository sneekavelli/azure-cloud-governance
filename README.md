# Azure Cloud Governance and Compliance

## Project Overview

A hands-on Azure engineering project demonstrating how
organisations can enforce governance, maintain compliance
and automate resource management.

## Business Problems

- Resources deployed in unauthorised geographical regions.
- Infrastructure without identifiable ownership.
- Inconsistent resource metadata and cost allocation.
- Manual compliance checks and remediation.
- Excessive administrative permissions.

## Technologies

- Microsoft Azure
- Azure Resource Manager
- Azure CLI
- Azure Policy
- Azure Policy Insights
- Microsoft Entra ID
- Azure RBAC
- System-assigned managed identities
- Azure Virtual Networks
- JSON
- Bash
- Git and GitHub

## Implemented Governance Controls

| Policy | Effect | Purpose |
|---|---|---|
| Allowed locations | Deny | Restrict deployments to UK South |
| Require ownership tag | Deny | Enforce resource ownership metadata |
| Inherit Environment tag | Modify | Automatically populate missing environment metadata |

## Testing Results

- Approved UK South deployment: Successful.
- Unauthorised East US deployment: Blocked.
- Deployment without Owner tag: Blocked.
- Deployment with required metadata: Successful.
- Automatic Environment tag inheritance: Successful.
- Manual remediation of existing resources: Successful.
- Temporary resource-level policy exemption: Successful.

Initial compliance improved from 75% to 100%
across four policy evaluations involving two virtual
networks.

## Engineering Principles

- Governance as code
- Preventative security controls
- Resource group-scoped governance
- Reusable policy parameters
- Identity-based access management
- Least-privilege access considerations
- Compliance monitoring
- Controlled policy exemptions
- Infrastructure troubleshooting
- Resource ownership and accountability

## Roadmap

- [x] Azure resource group deployment
- [x] Location restrictions
- [x] Mandatory resource tagging
- [x] Compliance evaluation
- [x] Manual remediation
- [x] Automatic tag inheritance
- [x] Managed identity and RBAC configuration
- [x] Temporary policy exemptions
- [ ] Automated remediation task
- [ ] Custom policy definitions
- [ ] Policy initiatives
- [ ] Terraform infrastructure deployment
- [ ] GitHub Actions CI/CD pipeline
- [ ] Automated compliance testing

## Project Status

Active development and hands-on learning lab.

This project supports my continued development in
Azure Cloud Engineering, DevOps and AZ-104 studies.

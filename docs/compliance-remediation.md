# Azure Policy Compliance Remediation

## Objective
Identify and remediate non-compliant Azure infrastructure
without deleting or redeploying resources.

## Policies
- Restrict deployments to UK South.
- Require an Owner tag on resources.

## Issue
The virtual network vnet-uk-test was created before
the ownership policy was assigned and lacked an Owner tag.

## Resolution
- Identified the non-compliant resource using Policy Insights.
- Retrieved its resource ID using Azure CLI.
- Applied missing tags using the Merge operation.
- Triggered an on-demand policy compliance scan.
- Validated the updated compliance results.

## Results
- Before remediation: 3/4 evaluations compliant (75%).
- After remediation: 4/4 evaluations compliant (100%).
- Both virtual networks are compliant.
- No infrastructure redeployment was required.

## Engineering Principles
- Preventative and corrective governance.
- Non-destructive configuration changes.
- Resource ownership and accountability.
- Compliance monitoring and validation.
- Resource group-level policy enforcement.
- Reusable CLI variables and JSON parameters.

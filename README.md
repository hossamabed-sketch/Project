# Project Overview

This repository contains a single AWS CloudFormation template (`codee.yml`) that provisions a full 3-tier AWS environment.

## General Structure

- **Parameters**: configurable inputs for AMI, instance sizing, DB settings, SSH source CIDR, and key pair.
- **Networking**: one VPC, two public subnets, two private app subnets, two private data subnets.
- **Routing**: internet gateway and public route table for public subnets; one NAT gateway plus private route table for private subnets.
- **Security**: layered security groups for ALB, bastion, web tier, app tier, and data tier.
- **Compute**:
  - Bastion host in a public subnet.
  - Web tier with ALB + launch template + Auto Scaling group.
  - App tier with launch template + Auto Scaling group in private app subnets.
- **Data tier**: Multi-AZ MySQL RDS instance in private data subnets.
- **Storage**: private S3 bucket intended for backups.
- **Outputs**: ALB DNS name, bastion public IP, and backup bucket name.

## Important Things to Know

1. **Single-template architecture**
   - Everything is managed from one CloudFormation file (`codee.yml`).
   - Any change to infrastructure behavior typically starts with template edits.

2. **Network isolation model**
   - Public exposure is primarily through the ALB and bastion host.
   - App and database tiers are in private subnets and accessed indirectly.

3. **Security flow**
   - Traffic is constrained by security-group chaining:
     - Internet -> ALB (80)
     - ALB -> Web tier (80)
     - Web tier -> App tier (80)
     - App tier -> RDS MySQL (3306)
   - SSH to internal tiers is designed to pass through bastion.

4. **Bootstrapping is minimal**
   - Web instances install Apache and return a static page.
   - App instances only write a placeholder status file.
   - You will likely extend UserData or switch to configuration management for real apps.

5. **Operational caveats**
   - NAT is single-AZ (one NAT gateway), which is cost-efficient but less resilient than multi-AZ NAT.
   - Template pins RDS to `gp2` and MySQL `8.0`; revisit for modernization/cost/performance.
   - Default SSHLocation is open (`0.0.0.0/0`), which should be tightened before production use.

## Suggested Learning Path (What to Learn Next)

1. **CloudFormation fundamentals**
   - Understand `Ref`, `GetAtt`, and dependency behavior.
   - Learn change sets, stack updates, and rollback troubleshooting.

2. **AWS networking design**
   - Deepen understanding of route tables, NAT tradeoffs, and subnet zoning.
   - Compare this model against VPC best-practice reference architectures.

3. **Security hardening**
   - Restrict bastion access and consider SSM Session Manager instead of SSH.
   - Add encryption controls (RDS storage/KMS, S3 encryption and lifecycle).

4. **Scalability and reliability**
   - Add health checks and scaling policies for ASGs.
   - Consider dual NAT gateways and more explicit fault-domain controls.

5. **Application delivery workflow**
   - Replace placeholder user data with real app deployment pipelines.
   - Add observability: CloudWatch logs/alarms, dashboards, and runbooks.

## Quick Start for Newcomers

1. Read `codee.yml` top-to-bottom once to understand resource ordering.
2. Map each resource to one architecture layer (network, security, compute, data).
3. Deploy in a non-production AWS account and inspect resources in console.
4. Make one small change (for example, tighter `SSHLocation`) and perform a stack update.


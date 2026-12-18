# Network Architecture

## Address Allocation

Cloud CIDR: 10.33.0.0/16

| Subnet | CIDR | Gateway | Purpose |
|---|---|---|---|
| Public | 10.33.1.0/24 | 10.33.1.1 | Web services |
| Private | 10.33.2.0/24 | 10.33.2.1 | Application services |
| Security | 10.33.3.0/24 | 10.33.3.1 | Monitoring and logging |
| Management | 10.33.4.0/24 | 10.33.4.1 | Administration |

## Planned Security Policies

- Default-deny inter-subnet traffic.
- Restrict administrative SSH to management systems.
- Permit only required application traffic.
- Centralize security logs.
- Prevent unsolicited external access.
- Preserve existing host networks and services.

## AWS Architectural Concepts

- Virtual Private Cloud (VPC)
- Public and private subnets
- Route tables
- Security groups
- Least privilege
- Defense in depth

## Deployment Status

Architecture planned. Infrastructure not yet provisioned.

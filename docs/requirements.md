# Requirements

## Goal
Host the Avilax LLC website on AWS, with all infrastructure defined as code using Terraform.

## Functional requirements
- Static website: who we are, services (cloud, automation, AI) and contact.
- Custom domain with HTTPS.

## Non-functional requirements
- All infrastructure created with Terraform (no manual changes in the console).
- Monthly cost under $5.
- Protection against unexpected bills from traffic spikes or attacks (kill switch).
- Documented so anyone can deploy or destroy it.

## Out of scope (for now)
- Blog, database, user login.

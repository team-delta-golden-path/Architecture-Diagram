<p align="center">
  <img src="assets/banner.png" alt="Architecture Diagram" width="100%">
</p>

One picture of the whole Linkly platform, from a developer's request to a live service on AWS. It shows a new engineer how the workflows, pipelines and AWS resources fit together before they read any code.

[![Linkly Golden Path architecture diagram](assets/architecture-diagram.png)](Linkly-golden-path%20-%20Architecture%20Diagram.jpeg)

Select the picture to open it at full size.

## How it works

1. A developer fills in the GitHub issue form with the service's name and what it needs. Automation turns the answers into a pull request.
2. GitHub Actions runs the checks: formatting, validation, TFLint and a Trivy security scan. It also posts a Terraform plan, which previews what will be created.
3. A second reviewer approves and merges the pull request.
4. Terraform creates the approved AWS resources. GitHub Actions builds the image, scans it with Trivy, pushes it to Amazon ECR, the image registry, and signs it.
5. The push to ECR triggers EventBridge and a Lambda function, which tell the platform the image is ready. Once the resources, repository and image are all ready, the GitOps config is updated.
6. Argo CD, which keeps the cluster matched to Git, pulls the change and deploys the service to dev.
7. A promote pull request carries the same image from dev to prod. Once it has two approvals and is merged, Argo CD updates prod.

Platform engineers follow the same pattern for Terraform and Helm changes: a pull request, automatic checks, approval from a second engineer, then release. A change to the shared Helm chart reaches dev and prod at the same time.

## What's inside

| Area of the diagram | What it shows | Where it is built |
| --- | --- | --- |
| Developer Workflow | How a request becomes a live service | [linkly-golden-path](https://github.com/team-delta-golden-path/linkly-golden-path) and [linkly-workflows](https://github.com/team-delta-golden-path/linkly-workflows) |
| Platform Engineer Workflow | How Terraform and Helm changes are checked, approved and released | [linkly-platform](https://github.com/team-delta-golden-path/linkly-platform) and [linkly-gitops](https://github.com/team-delta-golden-path/linkly-gitops) |
| AWS Cloud | The network, cluster, databases and other AWS services | [linkly-platform/terraform](https://github.com/team-delta-golden-path/linkly-platform/tree/main/terraform) |
| Platform Add-ons | The shared tools for deployment, routing, security and monitoring | [linkly-platform/terraform](https://github.com/team-delta-golden-path/linkly-platform/blob/main/terraform/README.md) |
| App Services | Where each team's services run | [linkly-gitops](https://github.com/team-delta-golden-path/linkly-gitops) |

## Good to know

- **One way in for visitors.** Traffic passes through the internet gateway and Network Load Balancer to Traefik, which sends each web address to the right service.
- **Spread across three zones.** The diagram shows the prod layout, which uses three Availability Zones (separate AWS data centre locations). Dev is a smaller version with its own network and cluster.
- **No stored AWS keys.** Pipelines use the Plan, Apply and ECR Push OIDC roles. OIDC lets GitHub prove who it is and get short-lived access to AWS.
- **The cluster's controls are private.** Engineers and pipelines reach them through the Tailscale subnet router, over a private network.
- **Problems are fixed the same way.** A revert is a pull request too, so it goes through the same checks and approval.

## Learn more

- [All architecture decisions](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/README.md)
- [ADR-0004: how traffic reaches services](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/0004-ingress.md)
- [ADR-0005: how Argo CD deploys services](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/0005-gitops.md)
- [ADR-0007: one NAT gateway](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/0007-use-one-zonal-nat-gateway.md)
- [ADR-0015: private cluster access](https://github.com/team-delta-golden-path/linkly-golden-path/blob/main/docs/adrs/0015-use-tailscale-private-eks-api.md)
# repo-infra-k8s

Terraform modules that create the network, the Amazon EKS cluster, the container registry and the Kubernetes resources that run an auto repair shop REST API.

[![CI](https://github.com/JairNunes/repo-infra-k8s/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/JairNunes/repo-infra-k8s/actions/workflows/ci-cd.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
![Terraform](https://img.shields.io/badge/Terraform-%3E%3D_1.5-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon-EKS-FF9900?style=flat-square)
![Amazon ECR](https://img.shields.io/badge/Amazon-ECR-FF9900?style=flat-square)

## What this project shows

- **Three modules composed per environment.** `vpc`, `eks` and `k8s-resources` are wired together in [`environments/prod/main.tf`](environments/prod/main.tf). The Kubernetes provider is configured from the EKS module outputs and a short-lived token, with no kubeconfig file.
- **Worker nodes in private subnets.** Two public and two private subnets across two availability zones; the node group gets only the private ones, and the subnets carry the `kubernetes.io/role/elb` and `internal-elb` tags used for load balancer placement ([`modules/vpc/main.tf`](modules/vpc/main.tf), [`modules/eks/main.tf`](modules/eks/main.tf)).
- **Cluster basics declared explicitly.** Control plane logs (`api`, `audit`, `authenticator`), an IAM OIDC provider, the three core add-ons, and an ECR repository with scan on push and a rule that keeps the last 10 images ([`modules/eks/main.tf`](modules/eks/main.tf)).
- **A workload that is sized and probed.** The Deployment sets CPU and memory requests and limits and readiness and liveness probes on `/health`. The HPA scales on CPU and memory, fast on the way up and slow on the way down ([`modules/k8s-resources/main.tf`](modules/k8s-resources/main.tf)).
- **Remote, locked state and a manual-only pipeline.** State lives in S3 with a DynamoDB lock ([`backend.tf`](environments/prod/backend.tf)). CI validates every push and changes AWS only when started by hand ([`ci-cd.yml`](.github/workflows/ci-cd.yml)).

## Architecture

```mermaid
flowchart TB
    users["API clients"]
    pipeline["repo-app pipeline"]
    rds[("RDS PostgreSQL<br/>repo-infra-db")]
    notify["Notify endpoint<br/>repo-lambda-auth"]

    subgraph created["Created by this repository"]
        ecr["ECR repository"]
        cp["EKS control plane"]
        subgraph vpc["VPC 10.0.0.0/16 in two availability zones"]
            subgraph pub["Public subnets"]
                nlb["Network Load Balancer<br/>port 80"]
                nat["NAT gateway"]
            end
            subgraph priv["Private subnets"]
                nodes["Managed node group<br/>2 to 4 nodes"]
                pods["Deployment auto-repair-shop-api<br/>2 to 10 pods on port 3000"]
            end
        end
    end

    users --> nlb
    nlb --> pods
    cp --- nodes
    nodes --- pods
    pipeline -->|"docker push"| ecr
    ecr -->|"image pull"| nodes
    pods --> nat
    nat -->|"PostgreSQL on port 5432"| rds
    nat -->|"HTTPS"| notify
```

| Module | What gets created |
|---|---|
| [`modules/vpc`](modules/vpc/main.tf) | VPC (`10.0.0.0/16` default); two public and two private `/24` subnets in the first two availability zones; internet gateway; one Elastic IP and one NAT gateway in the first public subnet; one public and one private route table |
| [`modules/eks`](modules/eks/main.tf) | EKS cluster (Kubernetes `1.29` default) with public and private API endpoint; IAM roles for cluster and nodes; OIDC provider; managed node group in the private subnets (`t3.medium`, min 2, max 4, desired 2 by default; on-demand, Amazon Linux 2, 20 GB disk); add-ons `vpc-cni`, `coredns`, `kube-proxy`; ECR repository `<cluster_name>-app` |
| [`modules/k8s-resources`](modules/k8s-resources/main.tf) | Namespace (`auto-repair-shop` default); ConfigMap `app-config`; Secret `app-secrets`; Deployment `auto-repair-shop-api` (2 replicas, requests 200m and 256Mi, limits 500m and 512Mi); Service of type `LoadBalancer` with the NLB annotation, port 80 to 3000; HPA from 2 to 10 replicas at 70% CPU or 80% memory |

Values marked "default" come from [`environments/prod/variables.tf`](environments/prod/variables.tf); the rest are fixed in the modules.

- Requests enter through the load balancer that Kubernetes creates for the Service and reach the pods on port 3000.
- Pods read their settings from `app-config` and `app-secrets`. The image comes from the ECR repository, where the [repo-app](https://github.com/JairNunes/repo-app) pipeline pushes it.
- The database from [repo-infra-db](https://github.com/JairNunes/repo-infra-db) is in a different VPC. Pods reach it, and the notify endpoint from [repo-lambda-auth](https://github.com/JairNunes/repo-lambda-auth), through the NAT gateway.
- This repository defines no security groups; the cluster uses the one EKS creates.

## Tech stack

- Terraform `>= 1.5.0` (CI pins 1.7.5), providers `hashicorp/aws ~> 5.40` and `hashicorp/kubernetes ~> 2.30`
- Amazon VPC, EKS with a managed node group, ECR, IAM
- Kubernetes Deployment, Service and HorizontalPodAutoscaler v2
- S3 and DynamoDB for remote state
- GitHub Actions

## Run it locally

> **This creates billable AWS resources.** Run `terraform destroy` when you are done.

You need Terraform, the AWS CLI, `kubectl` and AWS credentials. The state bucket and lock table named in [`backend.tf`](environments/prod/backend.tf) must exist first; the commands are in the [repo-infra-db README](https://github.com/JairNunes/repo-infra-db#run-it-locally). You also need the database URL from `repo-infra-db` and a New Relic license key, because both variables are required.

```bash
cd environments/prod

export TF_VAR_database_url='<connection URL from repo-infra-db>'
export TF_VAR_jwt_secret='<same secret used by repo-lambda-auth>'
export TF_VAR_admin_password='<password for the API admin user>'
export TF_VAR_new_relic_license_key='<license key>'
export TF_VAR_notify_lambda_url='<NotifyEndpoint output of repo-lambda-auth>'   # optional

terraform init
terraform plan  -target=module.vpc -target=module.eks
terraform apply -target=module.vpc -target=module.eks   # VPC, EKS, node group, ECR

# Push an image to the ECR repository (the repo-app pipeline does this), then:
terraform apply                                         # namespace, config, Deployment, Service, HPA

aws eks update-kubeconfig --name oficina-mecanica-eks --region us-east-1
kubectl get pods -n auto-repair-shop

terraform destroy
```

Pass secrets only through `TF_VAR_*`. A `terraform.tfvars` file is not git-ignored in this repository. Kubernetes and provider versions are the ones that were current when the project was built; check them against what AWS supports today before applying.

### Inputs

| Name | Description | Default |
|---|---|---|
| `aws_region` | AWS region | `us-east-1` |
| `name_prefix` | Prefix for the VPC resource names | `oficina-mecanica` |
| `cluster_name` | EKS cluster name, also the prefix of IAM roles, node group and ECR repository | `oficina-mecanica-eks` |
| `kubernetes_version` | Kubernetes version of the cluster | `1.29` |
| `vpc_cidr` | VPC CIDR block | `10.0.0.0/16` |
| `node_instance_type` | Worker node instance type | `t3.medium` |
| `node_min_size`, `node_max_size`, `node_desired_size` | Node group scaling bounds and desired count | `2`, `4`, `2` |
| `namespace` | Kubernetes namespace for the API | `auto-repair-shop` |
| `image_tag` | Tag of the image pulled from ECR | `latest` |
| `admin_email` | Email of the API admin user | set in `variables.tf` |
| `notify_lambda_url` | URL of the notify endpoint; empty means the API skips notifications | `""` |
| `database_url` | PostgreSQL connection URL (sensitive) | none, required |
| `jwt_secret` | JWT signing secret (sensitive) | none, required |
| `admin_password` | Password of the API admin user (sensitive) | none, required |
| `new_relic_license_key` | New Relic license key (sensitive) | none, required |

### Outputs

| Name | Description |
|---|---|
| `cluster_name` | EKS cluster name |
| `cluster_endpoint` | URL of the Kubernetes API server |
| `ecr_repository_url` | ECR repository URL, the push target of the app pipeline |
| `namespace` | Kubernetes namespace |
| `service_load_balancer_hostname` | DNS name of the load balancer, empty until it is provisioned |
| `kubeconfig_command` | Ready-to-run `aws eks update-kubeconfig` command |

## Tests

There are no automated infrastructure tests. The static checks that CI runs also work locally and do not touch AWS: `terraform fmt -check -recursive` at the root, then `terraform init -backend=false` and `terraform validate` in `environments/prod`.

## Project structure

```
.
├── environments/
│   └── prod/              # composes the modules: providers, backend, variables, outputs
├── modules/
│   ├── vpc/               # VPC, subnets, internet gateway, NAT gateway, route tables
│   ├── eks/               # EKS cluster, node group, IAM roles, OIDC provider, add-ons, ECR
│   └── k8s-resources/     # namespace, ConfigMap, Secret, Deployment, Service, HPA
└── .github/workflows/
    └── ci-cd.yml          # validate on push, manual plan, apply and destroy
```

## Design decisions and trade-offs

- **Private nodes behind a single NAT gateway.** Nodes have no public addresses and all outbound traffic leaves through one NAT gateway in the first public subnet ([`modules/vpc/main.tf`](modules/vpc/main.tf)). One gateway instead of one per zone keeps the setup small. The cost: if that zone fails, pods in both private subnets lose outbound access, including the path to the database, which sits in another VPC with no peering and is reached over its public endpoint.
- **Public cluster endpoint.** `endpoint_public_access = true` with no CIDR allow-list ([`modules/eks/main.tf`](modules/eks/main.tf)), so a laptop or a CI runner can use `kubectl` without a VPN. The API server is reachable from anywhere and is protected by IAM authentication only.
- **Secrets passed as Terraform variables.** Sensitive inputs arrive as `TF_VAR_*` (repository secrets in CI) and become the Kubernetes Secret `app-secrets`. They are also stored in the Terraform state (S3 object with `encrypt = true`). `DATABASE_URL`, which embeds the database password, goes into the ConfigMap instead of the Secret ([`modules/k8s-resources/main.tf`](modules/k8s-resources/main.tf)), and the cluster has no `encryption_config` block for a customer-managed KMS key ([`modules/eks/main.tf`](modules/eks/main.tf)).
- **The pipeline targets two modules.** CI runs `plan`, `apply` and `destroy` with `-target=module.vpc -target=module.eks`, because the Kubernetes resources need cluster credentials that the runner does not have ([`ci-cd.yml`](.github/workflows/ci-cd.yml)). `module.k8s_resources` is applied from a workstation. `-target` leaves part of the configuration unmanaged by the pipeline.
- **Kubernetes objects have two owners.** The Deployment, Service, ConfigMap and HPA also exist as YAML in [repo-app/k8s](https://github.com/JairNunes/repo-app/tree/main/k8s), which that repository's pipeline applies with `kubectl`. That pipeline applies no Secret, so `app-secrets` comes only from this repository. The two definitions can drift, and the HPA has a different name in each place.
- **Autoscaling stops at the pods.** The HPA scales pods between 2 and 10, but this code installs only the `vpc-cni`, `coredns` and `kube-proxy` add-ons. The metrics-server that CPU and memory targets depend on has to be installed separately, and there is no node autoscaler, so the node count stays at `node_desired_size`. The image tag defaults to a mutable `latest`, which is easy for a demo and weak for rollbacks.

## CI/CD

- **On push and pull request:** [`ci-cd.yml`](.github/workflows/ci-cd.yml) runs `terraform fmt -check` and `terraform validate` (after `terraform init -backend=false`). This job does not touch AWS and needs no credentials.
- **Manual only:** `plan`, `apply` and `destroy` run when the workflow is started by hand (`workflow_dispatch`, input `action` = `plan`, `apply` or `destroy`). They need the repository secrets `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `DATABASE_URL`, `JWT_SECRET`, `ADMIN_PASSWORD`, `NEW_RELIC_LICENSE_KEY` and `NOTIFY_LAMBDA_URL`.
- Nothing is applied automatically on push, because the AWS environment is not kept running.

## Related repositories

- [repo-app](https://github.com/JairNunes/repo-app): NestJS REST API for the auto repair shop, deployed to EKS
- [repo-lambda-auth](https://github.com/JairNunes/repo-lambda-auth): Lambda functions for customer authentication by national ID (CPF) and notifications
- [repo-infra-k8s](https://github.com/JairNunes/repo-infra-k8s): Terraform for the VPC, EKS cluster, ECR and Kubernetes resources (this repository)
- [repo-infra-db](https://github.com/JairNunes/repo-infra-db): Terraform for the RDS PostgreSQL instance and its connection secret

Deploy order: `repo-infra-db`, `repo-lambda-auth`, `repo-infra-k8s`, then `repo-app`.

## Context

Started as a capstone project for a postgraduate program in software architecture (FIAP, 2026). I keep it public as a sample of how I design and build.

## License

MIT. See [LICENSE](LICENSE).

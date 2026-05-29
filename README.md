# Automate displaying EKS cluster information

**Technologies used:** Python, Boto3, AWS EKS

**Project Description:**

- Write a Python script that fetches and displays EKS cluster status and information

---

## Prerequisites

- [Python 3.12+](https://www.python.org/downloads/) and [uv](https://docs.astral.sh/uv/) for dependency management
- [Terraform](https://developer.hashicorp.com/terraform/install) for provisioning the EKS cluster
- An AWS account with permissions to manage EKS, EC2, and VPC resources

Install Python dependencies:

```shell
uv sync
```

Configure AWS credentials at `~/.aws/credentials`:

```conf
[default]
aws_access_key_id = AKIA...
aws_secret_access_key = ...
```

And the default region at `~/.aws/config`:

```conf
[default]
region = us-east-1
```

---

## Overview

![](./images/overview.png)

### 1. Provision the EKS cluster with Terraform

Copy the example variables file and adjust values as needed:

```sh
cp terraform.tfvars.example terraform.tfvars
```

Review the planned changes, then apply:

```sh
terraform init
terraform plan
terraform apply
```

![](./images/create-cluster.gif)

![](./images/instances.png)

### 2. Run the status check script

With the cluster running, fetch its status and information:

```sh
python3 eks-status-checks.py
```

![](./images/cluster-info.png)

### 3. Clean up

Tear down the cluster and all associated resources:

```sh
terraform destroy
```

---
Reference: https://www.techworld-with-nana.com/devops-bootcamp

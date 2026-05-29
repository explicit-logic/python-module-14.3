# Module 14 - Automation with Python

This repository contains a demo project created as part of my **DevOps studies** in the [TechWorld with Nana – DevOps Bootcamp](https://www.techworld-with-nana.com/devops-bootcamp).

**Demo Project:** Automate displaying EKS cluster information

**Technologies used:** Python, Boto3, AWS EKS

**Project Description:**

- Write a Python script that fetches and displays EKS cluster status and information

---

## Prerequisites

Install Python dependencies with [uv](https://docs.astral.sh/uv/):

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

Overview

![](./images/overview.png)

### Create EKS cluster with TF

Create a vars file
```sh
cp terraform.tfvars.example terraform.tfvars
```

Apply terraform
```sh
terraform plan
terraform apply
```

![](./images/create-cluster.gif)

![](./images/instances.png)


### Implementation

Run

```sh
python3 eks-status-checks.py
```

Result
![](./images/cluster-info.png)

### Clean up

Run
```sh
terraform destroy
```

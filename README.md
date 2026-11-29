# Terraform Multi-Environment Guide

![Terraform](https://img.shields.io/badge/Terraform-1.9%2B-7B42BC?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20RDS%20%7C%20VPC-FF9900?style=flat-square)
![Environments](https://img.shields.io/badge/Environments-dev%20%7C%20staging%20%7C%20prod-blue?style=flat-square)
![IaC](https://img.shields.io/badge/IaC-declarative-green?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

> One codebase. Three environments. Zero copy-paste.

## TL;DR

Running dev, staging, and prod on Terraform usually degenerates into copy-pasted directories that drift apart. The fix is a boring, reliable pattern: **shared modules** holding the real infrastructure code, plus **thin per-environment stacks** that only differ in variables — backed by **remote state with locking** so teams don't stomp on each other.

Think of it like a restaurant: one recipe book (the modules), three kitchens (dev, staging, prod) that cook from the same recipes but at different scales — a tasting portion, a rehearsal dinner, and the full service. The recipe never changes between kitchens; only the quantities do.

```mermaid
flowchart TB
    Modules["Shared Modules<br/>(vpc, compute, database)"]
    Dev["envs/dev<br/>(small, cheap)"]
    Stage["envs/staging<br/>(prod-like)"]
    Prod["envs/prod<br/>(HA, backups)"]
    State["Remote State<br/>(S3 + DynamoDB locks)"]
    Modules --> Dev
    Modules --> Stage
    Modules --> Prod
    Dev --> State
    Stage --> State
    Prod --> State
```

**Contents:** [The problem](#the-problem-with-copy-paste-environments) · [Architecture](#architecture) · [How each piece works](#how-each-piece-works) · [Workspaces vs modules](#pick-your-strategy-workspaces-vs-directories-vs-modules) · [Per-environment sizing](#per-environment-sizing) · [Quick start](#quick-start-one-module-three-environments) · [Best practices](#best-practices) · [Troubleshooting](#troubleshooting)

## The Problem With Copy-Paste Environments

Most teams start with `terraform apply` in one folder, then "duplicate for prod" — and six months later:

- **Drift** — prod got a security group rule that dev never saw; nobody knows which environment is "correct". Like photocopying a recipe, hand-editing each copy, and later having no idea which copy is the real one.
- **Copy-paste bugs** — a change made in `prod/` but forgotten in `staging/`.
- **State file chaos** — `terraform.tfstate` on someone's laptop, or worse, three people applying against the same local state.
- **No safe testing ground** — staging isn't prod-like, so prod is where you discover the bugs.

The pattern in this repo fixes all four: modules are written once and reused, each environment is just configuration, and state lives in S3 with DynamoDB locking.

## Architecture

![Terraform multi-environment architecture](architecture.svg)

How the pieces fit:

1. **Shared modules** (`modules/`) — the only place real infrastructure code lives: VPC, compute, database. Versioned, tested, boring.
2. **Environment stacks** (`envs/dev`, `envs/staging`, `envs/prod`) — thin wrappers that call the modules with different `*.tfvars`. Dev is small and cheap; prod is multi-AZ with backups.
3. **Remote state** — one S3 bucket, one state file per environment (`envs/dev.tfstate`, …), DynamoDB table for apply-time locking.
4. **CI/CD** — `terraform plan` on every PR (against the right environment's state), `apply` only from main after review.

## How Each Piece Works

### 1. Shared modules — the recipe book

A **module** is a reusable package of Terraform code: a folder with its own `.tf` files that creates one logical thing (a VPC, a compute tier, a database). You call it with inputs and get outputs back — exactly like calling a function in code.

Analogy: a module is a recipe card. It says "to make a VPC you need subnets, route tables, and a NAT gateway" — but it doesn't say *how big*. The size comes from whoever uses the card. Write the recipe once, cook it three times.

- Modules live in `modules/vpc`, `modules/compute`, `modules/database`.
- A module must never contain `if var.environment == "prod"`. If it does, the abstraction leaked: the recipe is deciding the serving size instead of the kitchen. See [Best practices](#best-practices).

### 2. Environment stacks — the three kitchens

An **environment stack** is a thin folder (`envs/dev/`) whose `main.tf` does almost nothing except call the modules and pass in values. All three stacks look nearly identical; the only differences are the backend `key` and the `.tfvars` file.

Analogy: same recipe, different order slip. Dev orders "1 small server, 1 AZ, no backup". Prod orders "3 large servers, 3 AZs, 30 days of backups". The kitchen (module) cooks whatever the slip says.

```hcl
# envs/dev/main.tf — envs/staging and envs/prod look the same,
# only the tfvars change

module "app" {
  source = "../../modules/compute"

  name          = "dev"
  subnet_ids    = module.network.private_subnet_ids
  instance_type = "t3.small"   # prod.tfvars says "m6i.large"
  min_capacity  = 1            # prod.tfvars says 3
  max_capacity  = 2            # prod.tfvars says 9
}
```

### 3. Remote state in S3 — the shared notebook

Terraform keeps a **state file**: a JSON record of everything it manages, mapping your code to real AWS resources. With local state, that file lives on one laptop — lose the laptop, lose the map; two people applying at once, and the map gets corrupted.

**Remote state** stores that file in an S3 bucket instead, so the whole team reads the same map. One bucket, one key per environment:

| Environment | State key |
|---|---|
| dev | `envs/dev.tfstate` |
| staging | `envs/staging.tfstate` |
| prod | `envs/prod.tfstate` |

Analogy: local state is a notebook in one person's pocket; remote state is the same notebook pinned on the wall where everyone can see it — and only one person can write in it at a time (see locking below).

> **Bootstrap first:** the S3 bucket and DynamoDB table must exist *before* the first `terraform init`, because Terraform can't create the bucket it stores its own state in. Create them once, manually or with a tiny bootstrap script, then never touch them again.

### 4. State locking with DynamoDB — the bathroom lock

Even with remote state, two people running `terraform apply` at the same moment would both read the same state, both write, and one would overwrite the other. **Locking** fixes this: before applying, Terraform writes a lock row into a DynamoDB table. A second apply sees the lock and refuses to run until the first one finishes (or the lock is released).

Analogy: it's the lock on a bathroom door. It doesn't do the work — it just guarantees one person at a time. If an apply crashes mid-run, the lock can stick; see [Troubleshooting](#troubleshooting) for the safe way to release it.

### 5. `*.tfvars` files — the order slip

A **tfvars file** is a plain list of variable values for one environment: instance sizes, capacity, backup days. It contains no logic — just numbers and strings. This is the *only* place dev, staging, and prod are allowed to differ.

```hcl
# envs/prod.tfvars — the whole difference between prod and dev, in one file
environment  = "prod"
region       = "ap-southeast-1"
vpc_cidr     = "10.3.0.0/16"
instance_type = "m6i.large"
min_capacity  = 3
max_capacity  = 9
multi_az      = true
backup_days   = 30
```

Rule of thumb: if a difference between environments can't be expressed as a variable value, your module boundary is wrong — split the module or add a variable, don't add an `if`.

### 6. CI/CD: plan on PR, apply on merge

The workflow that makes all of this safe:

1. Developer opens a PR changing a module or a tfvars file.
2. CI runs `terraform plan` against the right environment's state and posts the output on the PR. Everyone sees exactly what will change *before* anything happens.
3. After review, the PR merges to `main` and CI runs `terraform apply`.
4. Nobody runs `apply` from a laptop. Ever.

Analogy: `plan` is reading the order back to the customer before cooking; `apply` is cooking. You never cook an order you haven't read back.

## Pick Your Strategy: Workspaces vs Directories vs Modules

| | Terraform Workspaces | Directory per environment (no modules) | Shared modules + thin env stacks ✅ |
|---|---|---|---|
| Code reuse | Same code, `terraform.workspace` switches | Copy-paste between folders | Write once, call everywhere |
| Blast radius | One state file per workspace (easy to mix up) | Separate states | Separate states, clear boundaries |
| Drift risk | Medium (conditional logic creeps in) | High (folders diverge silently) | Low (differences live only in tfvars) |
| Tooling | Built-in (`terraform workspace`) | Just folders | Folders + module registry/versioning |
| Best for | Simple, identical environments | Never (don't do this) | Real teams, real prod |

Rule of thumb: workspaces are fine for ephemeral copies (PR previews, personal sandboxes). For **dev/staging/prod**, use shared modules with per-environment stacks.

## Per-Environment Sizing

The sizing map in [`main.tf`](main.tf) — the only place the environments differ in code. Everything bigger than this belongs in a `*.tfvars` file.

| | dev | staging | prod |
|---|---|---|---|
| Availability Zones | 1 | 2 | 3 |
| Instance type | t3.small | m6i.large | m6i.large |
| Min / max capacity | 1 / 2 | 2 / 4 | 3 / 9 |
| DB class | db.t3.micro | db.m6i.large | db.m6i.xlarge |
| Multi-AZ DB | No | Yes | Yes |
| Backup retention | 0 days | 7 days | 30 days |

Notice the shape: dev is deliberately cheap (one AZ, no backups) because it's a scratchpad; staging mirrors prod's shape at half the size because its whole job is catching prod bugs early; prod pays for redundancy because downtime is the most expensive line item.

## Quick Start: One Module, Three Environments

The whole pattern fits in one file. This is the shape of every environment stack:

```hcl
# envs/dev/main.tf (envs/staging and envs/prod look the same,
# only the tfvars change)

terraform {
  required_version = ">= 1.9.0"

  backend "s3" {
    bucket         = "acme-terraform-state"
    key            = "envs/dev.tfstate"   # staging/prod use their own key
    region         = "ap-southeast-1"
    dynamodb_table = "acme-terraform-locks"
    encrypt        = true
  }
}

module "network" {
  source = "../../modules/vpc"

  name               = "dev"
  cidr_block         = "10.1.0.0/16"
  availability_zones = 2
}

module "app" {
  source = "../../modules/compute"

  name          = "dev"
  subnet_ids    = module.network.private_subnet_ids
  instance_type = "t3.small"   # prod.tfvars says "m6i.large"
  min_capacity  = 1            # prod.tfvars says 3
  max_capacity  = 2            # prod.tfvars says 9
}
```

Plan and apply per environment — never from the wrong directory:

```bash
cd envs/staging
terraform init
terraform plan -var-file=staging.tfvars
terraform apply -var-file=staging.tfvars
```

The full working example is in [`main.tf`](main.tf) — it includes the backend, the sizing-per-environment maps, and the module calls with per-env overrides.

## Best Practices

1. **Modules hold logic; environments hold configuration.** If you find an `if var.env == "prod"` inside a module, the abstraction leaked. Move the decision into a variable or a tfvars file.
2. **One state file per environment.** A bad apply in dev must never be able to touch prod state. Separate keys, separate blast radius.
3. **Lock your state.** S3 without DynamoDB locking is a race condition waiting for a Friday afternoon. (Terraform 1.9+ also supports native S3 locking via `use_lockfile` — same idea, no DynamoDB table needed for new setups.)
4. **Staging must be prod-like.** If staging is a t3.micro and prod is an auto-scaling fleet, staging tests nothing. Same shape, smaller size.
5. **Plan on PR, apply on merge.** `terraform plan` output belongs in the pull request; `apply` runs from CI on main, never from a laptop.
6. **Pin your module versions.** A stack that calls `source = "../../modules/vpc"` is fine inside one repo, but once modules are shared across repos, pin them (`?ref=v1.2.0` or a registry version). An unpinned module is a surprise waiting for the next `init`.
7. **Never commit state or secrets.** `.tfstate` files and `*.tfvars` with real credentials belong in `.gitignore`, never in git. State contains resource IDs and sometimes sensitive values in plaintext.
8. **One VPC CIDR per environment, no overlaps.** Dev `10.1.0.0/16`, staging `10.2.0.0/16`, prod `10.3.0.0/16`. Overlapping CIDRs in a shared account make VPC peering and debugging miserable later.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Error acquiring the state lock` after a crashed apply | A stale DynamoDB lock row from the interrupted run | Check no apply is actually running, then `terraform force-unlock <LOCK_ID>` — use the exact lock ID from the error, never delete the DynamoDB row by hand |
| `apply` changed prod when you meant staging | You ran it from the wrong `envs/` directory (or the backend `key` still says `dev`) | `cd` into the right directory first; add `echo "ENV: $(basename $PWD)"` to your deploy wrapper as a guard |
| `Backend configuration changed` on `init` | The `backend "s3"` block changed (bucket/key/region) | Run `terraform init -reconfigure` — it re-reads the backend without touching state |
| `plan` shows changes nobody made | Drift: someone changed a resource in the AWS console | `terraform plan -refresh-only` to see the drift, then either `apply` to bring code in line or fix the console change and re-plan |
| `NoSuchBucket` on first `init` | The state bucket doesn't exist yet | Create the bucket + DynamoDB lock table first (bootstrap step) — Terraform can't create its own state backend |
| Workspace confusion: `terraform workspace list` shows unexpected envs | A teammate used workspaces instead of directory stacks | Migrate to directory-per-environment stacks; workspaces are for ephemeral copies, not dev/staging/prod |

## Repository Layout

```
.
├── README.md            # this guide
├── architecture.svg     # modules → environments → remote state diagram
└── main.tf              # environment stack: backend, modules, per-env sizing
```

## Try It Yourself

No quiz — instead, build the pattern with your own hands:

1. Copy `main.tf` into `envs/dev/main.tf` and `envs/prod/main.tf`, changing only the backend `key` and the `environment` variable.
2. Write a `prod.tfvars` that doubles dev's capacity and turns on Multi-AZ + 30-day backups. Run `terraform plan -var-file=prod.tfvars` and read the diff — every change should trace back to a variable, not a code branch.
3. Deliberately run `plan` from the wrong directory and watch which state file it reads. Then add a guard (a wrapper script or a `Makefile` target) that refuses to run outside the intended `envs/<name>` folder.
4. Simulate a stuck lock: start an `apply`, kill it mid-run, then release the lock safely with `terraform force-unlock`.

---

Built as a daily cloud-engineering write-up. PRs welcome — reviewed, planned, then applied. 🤝

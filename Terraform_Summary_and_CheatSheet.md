
# 🚀 Terraform Summary & Quick Reference Cheat Sheet  
This document contains two parts:  
1️⃣ Beginner-Friendly Terraform Learning Summary  
2️⃣ Terraform Quick Reference Cheat Sheet  

---  
# 🌟 **Terraform Beginner Summary — What This Lab Teaches**  

Terraform is a tool for **Infrastructure as Code (IaC)**. Instead of manually clicking in cloud UI, you write code to **create**, **change**, and **remove** cloud infrastructure automatically.  

### This lab teaches how to:
| Concept | Meaning |
|--------|--------|
| Build infrastructure | Create cloud resources |
| Change infrastructure | Modify resources without deleting everything |
| Destroy infrastructure safely | Clean environments |
| Manage dependencies | Ensure correct order of resource creation |
| Provisioning | Run scripts after resource creation |

---

## 📁 Terraform Configuration File — `main.tf`

```hcl
terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "3.5.0"
    }
  }
}

provider "google" {
  project = "GCP_PROJECT_ID"
  region  = "europe-west1"
  zone    = "europe-west1-b"
}

resource "google_compute_network" "vpc_network" {
  name = "terraform-network"
}
```

### What each part means:
| Block | Purpose |
|------|-------|
| terraform | Defines plugins needed |
| required_providers | Which cloud provider |
| provider | Cloud authentication/project |
| resource | Create infrastructure (VM, network) |

---

## ⚙ Terraform Core Commands

| Command | Purpose |
|--------|--------|
| `terraform init` | Set up terraform |
| `terraform plan` | Preview changes |
| `terraform apply` | Execute changes |
| `terraform show` | View state |
| `terraform destroy` | Delete infrastructure |
| `terraform taint` | Force recreate a resource |

---  

## 🔄 Resource Change Management

| Symbol | Meaning |
|------|--------|
| `+` | Create |
| `-` | Destroy |
| `~` | Modify |
| `-/+` | Recreate |

---

## 🔗 Dependencies

### Implicit
```hcl
nat_ip = google_compute_address.vm_static_ip.address
```

### Explicit
```hcl
depends_on = [google_storage_bucket.example_bucket]
```

---  

## 🧰 Provisioners

Run commands after creating resources:

```hcl
provisioner "local-exec" {
  command = "echo VM created"
}
```

Provisioners run **only on create**, use `terraform taint` to force recreate.

---  
---  
# 🧩 Terraform Cheat Sheet — Quick Reference  

## Terraform File Structure
```hcl
terraform {
  required_providers {
    google = {
      source = "hashicorp/google"
      version = "3.5.0"
    }
  }
}
```

### Resource block:
```hcl
resource "provider_resource_type" "local_name" {
  argument = "value"
}
```

---  

## Important Commands

| Command | Function |
|--------|---------|
| init | Download provider plugins |
| validate | Syntax check |
| fmt | Format files |
| plan | Preview |
| apply | Execute |
| destroy | Delete |
| refresh | Sync state |
| show | Inspect |
| taint | Recreate |

---  

## Provisioner Example

```hcl
provisioner "local-exec" {
  command = "echo Hello >> file.txt"
}
```

---  
## State File (.tfstate)

| Fact | Detail |
|------|-------|
| Stores resource metadata | Helps detect changes |
| Never modify manually | Can break infra |
| Can be remote | S3 / GCS / Terraform Cloud |

---  

## Variables

```hcl
variable "machine_type" {
  default = "e2-micro"
}
machine_type = var.machine_type
```

---

## Outputs

```hcl
output "instance_ip" {
  value = google_compute_instance.vm_instance.network_interface[0].access_config[0].nat_ip
}
```

---

## Terraform Workflow

| Step | Action |
|------|-------|
| Write code | `.tf` files |
| Init | Configure terraform |
| Plan | Preview |
| Apply | Execute |
| Change config | Update infra |
| Destroy | Delete |

---

### 📌 Final Tips
- Terraform is declarative.
- You describe the end state.
- Terraform figures out the steps.
- Version control your `.tf` files.
- NEVER commit the `.tfstate` file.

---  

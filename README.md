---

## 📘 What This Code Is

This section showcases my AWS cloud networking skills using **Markdown** for formatting and **Terraform (HCL)** for Infrastructure‑as‑Code.

### 📝 Markdown (GitHub Profile Formatting)
All headings, badges, lists, and descriptions in this README are written in **Markdown**, which GitHub automatically renders into a clean visual layout.  
Markdown is used for:
- Headings (`#`, `##`)
- Lists (`- item`)
- Badges (image links)
- Section dividers (`---`)
- Code blocks (triple backticks)

### ☁️ Terraform for AWS (Infrastructure as Code)
The AWS networking example in this profile is written in **Terraform**, using **HCL (HashiCorp Configuration Language)**.  
Terraform is used to:
- Build AWS cloud networks (VPCs, subnets, route tables)
- Automate infrastructure deployments
- Create repeatable, version‑controlled cloud environments
- Enforce consistent architecture across dev/stage/prod

### 🔧 AWS Networking Example (Terraform IaC)

```hcl
###############################################
# 🚀 AWS NETWORKING — VPC + SUBNETS + IGW + NAT
###############################################

provider "aws" {
  region = "us-east-1"
}

# ---------------------------------------------
# 🌐 VPC
# ---------------------------------------------
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name        = "prod-vpc"
    Environment = "Production"
  }
}

# ---------------------------------------------
# 🌍 Internet Gateway (Public Access)
# ---------------------------------------------
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "prod-igw"
  }
}

# ---------------------------------------------
# 🔓 Public Subnet (AZ A)
# ---------------------------------------------
resource "aws_subnet" "public_a" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-a"
    Tier = "Public"
  }
}

# ---------------------------------------------
# 🔒 Private Subnet (AZ A)
# ---------------------------------------------
resource "aws_subnet" "private_a" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "private-subnet-a"
    Tier = "Private"
  }
}

# ---------------------------------------------
# ⚡ NAT Gateway (Outbound Internet for Private)
# ---------------------------------------------
resource "aws_eip" "nat_eip" {
  vpc = true

  tags = {
    Name = "nat-eip"
  }
}

resource "aws_nat_gateway" "natgw" {
  allocation_id = aws_eip.nat_eip.id
  subnet_id     = aws_subnet.public_a.id

  tags = {
    Name = "nat-gateway"
  }
}

# ---------------------------------------------
# 🛣 Public Route Table (IGW Route)
# ---------------------------------------------
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name = "public-rt"
  }
}

resource "aws_route_table_association" "public_assoc" {
  subnet_id      = aws_subnet.public_a.id
  route_table_id = aws_route_table.public_rt.id
}

# ---------------------------------------------
# 🛣 Private Route Table (NAT Route)
# ---------------------------------------------
resource "aws_route_table" "private_rt" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.natgw.id
  }

  tags = {
    Name = "private-rt"
  }
}

resource "aws_route_table_association" "private_assoc" {
  subnet_id      = aws_subnet.private_a.id
  route_table_id = aws_route_table.private_rt.id
}

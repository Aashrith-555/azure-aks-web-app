# Azure AKS Hello World Project

## Overview
Complete Azure project using Azure CLI covering:
- Storage Account with Soft Delete + IP Restriction
- Virtual Network + Subnets
- Linux VM + NSG
- Docker + Git
- Hello World HTML App
- ACR + AKS
- CI/CD with Azure DevOps

## Project Structure
## Azure Resources
| Resource | Name |
|----------|------|
| Resource Group | CDPInterns-2473999-RG |
| Storage Account | mystorageacct26940 |
| VNet | myVNet2 |
| Linux VM | myLinuxVM |
| ACR | myacr27944 |
| AKS | myAKSCluster |

## CI/CD Flow
1. Push code to Azure Repos
2. Pipeline builds Docker image
3. Pushes image to ACR
4. Deploys to AKS
5. App live at http://20.236.192.56

## Prerequisites
- Azure CLI
- kubectl
- Docker
- Azure DevOps account

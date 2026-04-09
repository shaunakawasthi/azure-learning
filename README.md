# Azure Learning Project

## What this teaches
- Azure VNet and Subnets
- Virtual Machines (Linux)
- Jenkins CI/CD pipelines
- SSH-based deployment between VMs

## Architecture

```
Internet
    |
    +-- Azure VNet: 10.0.0.0/16 (learning-vnet)
            |
            +-- jenkins-subnet (10.0.1.0/24)
            |       jenkins-vm  [10.0.1.4]  → Jenkins on port 8080
            |
            +-- app-subnet (10.0.2.0/24)
                    app-vm  [10.0.2.4]      → nginx on port 80
```

## Files
- app/index.html       — the simple web app
- jenkins/Jenkinsfile  — the pipeline definition

## Setup Order
1. Create VNet + subnets in Azure Portal
2. Create jenkins-vm in jenkins-subnet
3. Create app-vm in app-subnet
4. Install Jenkins on jenkins-vm
5. Install nginx on app-vm
6. Push this repo to GitHub
7. Create Jenkins pipeline pointing to this repo
8. Trigger a build — watch it deploy!

## Key Concepts

| Term | What it means |
|---|---|
| VNet | Your private network in Azure |
| Subnet | A segment of your VNet for organizing resources |
| NSG | Network Security Group — firewall rules for a subnet |
| VM | A computer running in Azure |
| Jenkins | Automation server that runs your pipeline |
| Jenkinsfile | Script that defines your pipeline stages |
| SCP | Secure copy — how Jenkins sends files to app-vm |

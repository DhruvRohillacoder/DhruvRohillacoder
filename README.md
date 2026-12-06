<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D2FF,100:A78BFA&height=220&section=header&text=Dhruv%20Rohilla&fontSize=54&fontColor=ffffff&font=Outfit&animation=twinkling" alt="Waving gradient banner with Dhruv Rohilla" width="100%" />

<h1>DevOps &amp; Cloud Engineer</h1>

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&size=20&duration=3500&pause=900&color=00D2FF&center=true&vCenter=true&width=850&lines=Cloud+%26+DevOps+Engineer+%7C+Azure+%E2%80%A2+Terraform+%E2%80%A2+Docker+%E2%80%A2+Linux" alt="Cloud and DevOps Engineer | Azure, Terraform, Docker, Linux" />
<br />
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=3500&pause=1100&color=A78BFA&center=true&vCenter=true&width=1000&lines=Modular+IaC+%E2%80%A2+Hub-Spoke+%26+P2S+VPN+%E2%80%A2+DevSecOps+Pipelines+%E2%80%A2+Linux+Hardening" alt="Modular IaC, hub-spoke and P2S VPN, DevSecOps pipelines, Linux hardening" />

<p><b>Ex-Junior DevOps Engineer</b> · Azure infrastructure · Automation · Secure delivery</p>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dhruv-rohilla-03261a284/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dhruvrohilla9350@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=DhruvRohillacoder&style=for-the-badge&color=0A1120&label=PROFILE+VIEWS)](https://github.com/DhruvRohillacoder)

[Architecture Projects](#featured-enterprise-repositories--architecture-projects) · [Pillars](#architectural-pillars) · [Toolchain](#toolchain)

</div>

<div align="center">
<img src="https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure landing zones" />
<img src="https://img.shields.io/badge/Terraform-Modular%20IaC-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform modular IaC" />
<img src="https://img.shields.io/badge/DevSecOps-Continuous%20Validation-00D2FF?style=flat-square&logo=githubactions&logoColor=white" alt="DevSecOps continuous validation" />
<img src="https://img.shields.io/badge/Linux-Ubuntu%20Operations-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu operations" />
</div>

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D2FF,100:A78BFA&height=4&section=header&animation=twinkling" alt="Animated cyan to lavender divider" width="100%" /></div>

<hr />

## Executive summary

I design and document practical cloud foundations using **Microsoft Azure, Terraform, GitHub Actions, Linux, and Docker**. My focus is modular infrastructure, clear network boundaries, repeatable validation, and operationally cautious hardening. The examples below are architecture blueprints and reusable starting points; cloud resources require environment-specific review, credentials, and approval before deployment.

## Featured Enterprise Repositories & Architecture Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DhruvRohillacoder/azure-hub-spoke-landing-zone">01 · Azure Hub-Spoke Landing Zone</a></h3>
      Modular Terraform foundation for resource groups, segmented VNets, Linux compute, and Azure Bastion.
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DhruvRohillacoder/azure-p2s-vpn-gateway-infra">02 · Azure P2S VPN Gateway</a></h3>
      GatewaySubnet, VpnGw1, OpenVPN, root-certificate inputs, and workload network controls.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DhruvRohillacoder/devsecops-cicd-terraform-pipeline">03 · Terraform DevSecOps Pipeline</a></h3>
      Reusable formatting, validation, lint, security-scan, and plan-preview workflows.
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/DhruvRohillacoder/linux-hardening-docker-toolkit">04 · Linux Hardening &amp; Docker Toolkit</a></h3>
      Ubuntu baseline operations and a small multi-stage container delivery example.
    </td>
  </tr>
</table>

## Architectural pillars

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Azure Landing Zone &amp; Hub-Spoke</h3>
      Resource groups, VNet and subnet segmentation, hub-spoke peering, Linux VMs, and private administrative access through Bastion.
    </td>
    <td width="50%" valign="top">
      <h3>02 · P2S VPN &amp; Perimeter Security</h3>
      Dedicated GatewaySubnet, VpnGw1/OpenVPN, supplied root certificate data, NSGs, ASGs, and Bastion as distinct access controls.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Modular Terraform &amp; CI/CD</h3>
      Reusable modules, separate dev/prod inputs, state hygiene, and automated fmt, validate, lint, and security checks.
    </td>
    <td width="50%" valign="top">
      <h3>04 · Linux &amp; Container Delivery</h3>
      Ubuntu service and firewall baselines, Bash automation, Docker build stages, and Compose-based local workflows.
    </td>
  </tr>
</table>

## Architecture deep dives

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:A78BFA,100:00D2FF&height=4&section=header&animation=twinkling" alt="Animated lavender to cyan divider" width="100%" /></div>

### 1. Azure Landing Zone & Virtual Network Architecture

Resource groups provide lifecycle boundaries; a hub VNet hosts shared access services while spoke VNets isolate workloads. Subnets are purpose-specific, and peerings are explicit.

```mermaid
graph TD
    RG[Azure Resource Group] --> HUB[Hub VNet]
    RG --> DEV[Development Spoke VNet]
    RG --> PROD[Production Spoke VNet]
    HUB --> BASTION[Azure Bastion Subnet]
    HUB --> SHARED[Shared Services Subnet]
    DEV --> DEVSUB[Development Workload Subnet]
    PROD --> PRODSUB[Production Workload Subnet]
    HUB --> PEERDEV[Hub to Dev Peering]
    HUB --> PEERPROD[Hub to Prod Peering]
```

| Layer | Responsibility | Implementation standard |
| --- | --- | --- |
| Resource group | Environment lifecycle boundary | Keep ownership and deployment scope explicit |
| VNet and subnet | Address space and workload segmentation | Use non-overlapping CIDRs and purpose-named subnets |
| Peering | Connectivity between hub and spokes | Configure both directions and review forwarded-traffic requirements |
| Compute | Linux workload placement | Keep VM NICs private; use Bastion for administration |

### 2. Point-to-Site VPN Gateway & Network Security

P2S access terminates on a VpnGw1 gateway in the reserved `GatewaySubnet`. OpenVPN client configuration consumes public root-certificate data; certificate private keys stay outside Terraform and Git. NSGs and ASGs apply workload-level boundaries.

```mermaid
flowchart LR
    OP[Engineer Device] --> VPN[OpenVPN P2S Client]
    VPN --> GW[Azure VPN Gateway VpnGw1]
    GW --> GWS[GatewaySubnet]
    GWS --> VNET[Hub Virtual Network]
    VNET --> NSG[NSG Rules]
    NSG --> ASG[Application Security Group]
    ASG --> VM[Private Linux VM]
    OP --> BASTION[Azure Bastion]
    BASTION --> VM
```

| Control | Purpose | Standard |
| --- | --- | --- |
| GatewaySubnet | Isolates gateway infrastructure | Use the exact reserved subnet name and a gateway-appropriate prefix |
| P2S root certificate | Trust anchor for client authentication | Inject public certificate text as a protected deployment input |
| NSG | Filters subnet/NIC traffic | Default-deny inbound; document narrowly scoped exceptions |
| ASG | Groups workload NICs by role | Reference application roles instead of broad address ranges |
| Bastion | Browser-based private VM access | Avoid public IPs on administrative VMs |

### 3. Terraform Lifecycle & Modular IaC Standards

```mermaid
graph TD
    SRC[Terraform Source] --> FMT[terraform fmt]
    FMT --> INIT[terraform init]
    INIT --> VALIDATE[terraform validate]
    VALIDATE --> LINT[tflint]
    LINT --> SCAN[Security Scan]
    SCAN --> PLAN[terraform plan]
    PLAN --> REVIEW[Human Review]
    REVIEW --> APPLY[Approved Apply]
```

| Stage | Command or control | Standard |
| --- | --- | --- |
| Format | `terraform fmt -check -recursive` | Consistent formatting before review |
| Initialize | `terraform init -backend=false` in CI | No implicit access to a production state backend |
| Validate | `terraform validate` | Validate each root module after initialization |
| Lint / scan | `tflint` and IaC scanner | Treat findings as review inputs; pin tool versions in production |
| Plan | `terraform plan` | Inspect and approve before applying |
| State | Remote backend awareness | Encrypt and access-control remote state; never commit state or real tfvars |

### 4. DevSecOps CI/CD & Linux / Docker Operations

```mermaid
flowchart LR
    COMMIT[Pull Request Commit] --> FORMAT[Format Check]
    FORMAT --> VALIDATE[Terraform Validation]
    VALIDATE --> LINT[TFLint]
    LINT --> SECURITY[Configuration Security Scan]
    SECURITY --> REVIEW[Reviewed Plan Preview]
    REVIEW --> MERGE[Approved Merge]
    MERGE --> LINUX[Ubuntu Operations]
    LINUX --> CONTAINER[Docker Build and Compose]
```

| Area | Operational baseline |
| --- | --- |
| Ubuntu | Check service health, configure firewall deliberately, and validate SSH changes before reload |
| Bash | Use strict error handling, explicit prerequisites, and readable failure messages |
| Docker | Build from a minimal runtime stage, avoid embedding secrets, and pin production image digests |
| Compose | Keep local workflows explicit; do not treat development Compose as a production orchestrator |
| GitHub Actions | Least-privilege permissions, pull-request validation, and human approval for deployment |

## Toolchain

<div align="center">

**Cloud:** ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure CLI](https://img.shields.io/badge/Azure%20CLI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
&nbsp; **IaC:** ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![TFLint](https://img.shields.io/badge/TFLint-5C4EE5?style=flat-square)
&nbsp; **Delivery:** ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Containers:** ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
&nbsp; **Operations:** ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
&nbsp; **Workflow:** ![GitHub CLI](https://img.shields.io/badge/GitHub%20CLI-181717?style=flat-square&logo=github&logoColor=white)

</div>

<div align="center">
<img src="https://github-readme-stats.vercel.app/api?username=DhruvRohillacoder&show_icons=true&theme=tokyonight&bg_color=0A1120&hide_border=true" alt="GitHub statistics" />
<img src="https://github-readme-streak-stats.herokuapp.com?user=DhruvRohillacoder&theme=tokyonight&background=0A1120&hide_border=true" alt="GitHub contribution streak" />
<br />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=DhruvRohillacoder&layout=compact&theme=tokyonight&bg_color=0A1120&hide_border=true" alt="Top languages" />
<br />
<img src="https://github-readme-activity-graph.vercel.app/graph?username=DhruvRohillacoder&theme=tokyo-night&bg_color=0A1120&hide_border=true" alt="GitHub activity graph" width="95%" />
<br />
<img src="https://github-profile-trophy.vercel.app/?username=DhruvRohillacoder&theme=tokyonight&no-frame=true&no-bg=true&margin-w=8" alt="GitHub profile trophies" width="95%" />
</div>

<hr />

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:A78BFA,100:00D2FF&height=120&section=footer&animation=twinkling" alt="Waving gradient footer" width="100%" />
<b>Build securely · validate continuously · document clearly</b>
</div>

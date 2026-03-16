# Azure ExpressRoute Lab 🌐
Provisioning and managing an Azure ExpressRoute circuit from scratch — covering circuit creation, service key retrieval, and deprovisioning. Deployed with ARM templates across Canada Central region.

---

## 📋 Lab Overview
This lab covers end-to-end Azure ExpressRoute configuration for the fictional company **Contoso**, deploying and connecting resources using Equinix as the connectivity provider.

| Region | Resource |
|--------|----------|
| Canada Central | ExpressRoute Circuit (TestERCircuit) |
| Canada Central | ExpressRoute Resource Group |

---

## 🏗️ Architecture
- 1 ExpressRoute Circuit (Standard SKU - Metered)
- Provider: **Equinix**
- Peering Location: **Toronto**
- Bandwidth: **50 Mbps**
- Circuit Status: **Enabled**
- Provider Status: **Not Provisioned**

---

## 📁 Files
| File | Description |
|------|-------------|
| `TestERCircuit-template.json` | ARM template to create the ExpressRoute circuit |

---

## 🚀 Deployment Steps

### Task 1 — Create and Provision an ExpressRoute Circuit
1. Navigate to **ExpressRoute circuits** in the Azure Portal
2. Create a new circuit with the following settings:

| Setting | Value |
|---------|-------|
| Resource Group | `ExpressRouteResourceGroup` |
| Region | `Canada Central` |
| Circuit Name | `TestERCircuit` |
| Peering Location | `Toronto` |
| Provider | `Equinix` |
| Bandwidth | `50 Mbps` |
| SKU Tier | `Standard` |
| Billing Model | `Metered` |
| Resiliency | `Standard Resiliency` |

Deploy using ARM template:
```bash
az deployment group create \
  --resource-group ExpressRouteResourceGroup \
  --template-file TestERCircuit-template.json
```

### Task 2 — Retrieve the Service Key
- Navigate to **All services > Networking > ExpressRoute circuits**
- Open **TestERCircuit**
- Copy the **Service Key** and send it to your connectivity provider

| Property | Value |
|----------|-------|
| Service Key | `e28cec01-0698-4f6e-bfbe-a443dd67a14b` |
| Circuit Status | `Enabled` |
| Provider Status | `Not Provisioned` |

### Task 3 — Deprovisioning the Circuit
1. Ensure **Provider Status = Not Provisioned**
2. Unlink any connected Virtual Networks
3. Click **Delete** on the circuit
4. Confirm deletion — this stops billing ✅

---

## 📸 Screenshots

### ExpressRoute Circuit Overview — Service Key
![ExpressRoute Circuit](lab05-task2-expressroute-servicekey.PNG)

### All Resources
![All Resources](lab05-task2-all-resources.PNG)

---

## 🔧 Technologies Used
- Azure ExpressRoute
- ARM Templates
- Azure CLI
- Azure Portal

---

## 👤 Author
**Mina Gaballa**

# ☰ Table of Contents

- [What's In This Repository?](#-whats-in-this-repository)
- [Quick Guide for Deployment Options by Language](#-quick-guide-for-deployment-options-by-language)
- **[Template Scenarios](#-template-scenarios)**
  - [Scenario 1](#scenario-1-logic-app-standard-hosted-on-firewall-enabled-storage-account-with-user-assigned-managed-identity) Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity
  - [Scenario 2](#scenario-2-logic-app-standard-hosted-on-firewall-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-nat-gateway-public-ip-and-public-ip-prefix) Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with a NAT Gateway, Public IP, and Public IP Prefix
  - [Scenario 3](#scenario-3-logic-app-standard-hosted-on-firewall-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-an-sftp-enabled-storage-account) Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with an SFTP-enabled Storage Account
  - [Scenario 4](#scenario-4-logic-app-standard-hosted-on-firewall-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-private-endpoint-enabled-service-bus-namespace) Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with Private Endpoint-enabled Service Bus Namespace
  - [Scenario 5](#scenario-5-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity
  - [Scenario 6](#scenario-6-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-windows-vm) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM
  - [Scenario 7](#scenario-7-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-an-sftp-enabled-storage-account) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with an SFTP-enabled Storage Account
  - [Scenario 8](#scenario-8-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-private-endpoint-enabled-premium-tier-service-bus-namespace) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with Private Endpoint-enabled Premium-tier Service Bus Namespace
  - [Scenario 9](#scenario-9-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-windows-vm-and-file-share-mountedintegrated-with-logic-app) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM, and File Share mounted/integrated with Logic App
  - [Scenario 10](#scenario-10-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-windows-vm-and-file-share-mountedintegrated-with-logic-app-%EF%B8%8F-with-auto-shutdown-feature) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM, and File Share mounted/integrated with Logic App (⚠️ with Auto-Shutdown feature)
  - [Scenario 11](#scenario-11-logic-app-standard-hosted-on-firewall-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-sql-server-with-public-access-set-to-selected-networks-and-ips) Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with a SQL Server with Public Access set to Selected networks and IPs
  - [Scenario 12](#scenario-12-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-windows-sql-vm-and-private-endpoint-enabled-sql-serverdatabase-and-user-assigned-managed-identity-authentication) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows SQL VM and Private Endpoint-enabled SQL Server/Database and User-Assigned Managed Identity authentication
  - [Scenario 13](#scenario-13-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-windows-vm-hosting-msmq-server) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM hosting MSMQ Server
  - [Scenario 14](#scenario-14-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-private-endpoint-enabled-key-vault-and-usersystem-assigned-managed-identity-authentication) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Private Endpoint-enabled Key Vault and User/System-Assigned Managed Identity authentication
  - [Scenario 15](#scenario-15-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-with-an-app-setting-stored-in-an-azure-key-vault-secret) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, with an app setting stored in an Azure Key Vault secret
  - [Scenario 16](#scenario-16-logic-app-standard-hosted-on-private-endpoint-enabled-storage-account-with-user-assigned-managed-identity-integrated-with-a-private-endpoint-enabled-sql-serverdatabase-and-aadentra-id-authentication-your-user-id) Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Private Endpoint-enabled SQL Server/Database and AAD/Entra ID authentication (your User ID)


# 📦 What's In This Repository?

```text
📁 Logic App Consumption
├── 📁 ARM
│   ├── 📄 Scenario1File1.json
│   └── 📄 ...
├── 📁 Terraform
│   ├── 📄 Scenario1File1.tf
│   └── 📄 ...
📁 Logic App Standard
├── 📁 ARM
│   ├── 📄 Scenario1File1.json
│   └── 📄 ...
├── 📁 Bicep
│   ├── 📄 Scenario1File1.bicep
│   └── 📄 ...
📁 Workflow Files
├── 📦 WorkflowsN.zip
├── 📦 scenarioWorkflows.zip
└── 📄 README.md
```

# ⚡ Quick Guide for Deployment Options by Language

In this repository, there are ARM, Terraform, and Bicep deployment options for some/all template scenarios.

## 📄 ARM

**Option 1**: Directly deploy the template by clicking the Deploy to Azure button
<br>
**Option 2**: In the Azure Portal, search for "Deploy a custom template", and paste the desired template file contents in the editor.

## 💪 Bicep

1. Download the appropriate template .bicep file for your scenario
2. On the Azure Portal, open the Cloud Shell
3. Click on _Manage files_ > _Upload_ and select the .bicep file you just downloaded
4. Run the following commands and replace the parameter names:

```bash
az account set --subscription SUBSCRIPTION-NAME-OR-ID
az deployment group create --name DEPLOYMENT-NAME --resource-group RESOURCE-GROUP-NAME --template-file FILE-NAME.bicep
```
## 𝕋 Terraform

1. Download the appropriate template .tf file for your scenario
2. On the Azure Portal, open the Cloud Shell
3. Click on _Manage files_ > _Upload_ and select the .tf file you just downloaded
4. Run the following commands and replace the parameter names:

```bash
az account set --subscription SUBSCRIPTION-NAME-OR-ID
terraform init
terraform validate
terraform plan -out=tfplan
```

Enter the parameter names here when prompted.

```bash
terraform apply "tfplan"
```

# 📖 Template Scenarios
Below are the templates that are created for various scenarios, categorized by the Logic App resource type. Some templates will deploy non-Logic App resources to help with end-to-end testing.

## ① Logic App Standard

### Scenario 1: Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity
🧱

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario1File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario1File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

- Virtual Network + Subnet
- User-Assigned Managed Identity
- App Service Plan (WS1 SKU)
- Storage Account (Selected networks to VNET/Subnet)
- [Grant UAMI permissions on Storage]
- Logic App Standard (hosted on WS1)
- [Associates Logic App Standard with VNET/subnet]
  
</details>

***

### Scenario 2: Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with a NAT Gateway, Public IP, and Public IP Prefix
🧱 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario2File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario2File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + Subnet
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Selected networks to VNET/Subnet)
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - NAT Gateway
  - [Associates NAT Gateway with VNET/Subnet]
  - Deploy a Public IP
  - [Associates NAT Gateway with Public IP]
  - Deploy a Public IP Prefix
  - [Associates NAT Gateway with Public IP Prefix]

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Generate unique URL

1. Navigate to this URL to generate a custom endpoint webhook.site
2. Your unique URL will look something like: https://webhook.site/abcdefgh-ijkl-mnop-qrst-uvwxyzabcdef. Make a note of this.

#### Step 2: Deploy the above template

⚠️ In the **endpointURL** parameter, enter the value you stored from Step 1.

#### Step 3: Finish setting up the Logic App

1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **natgatewayWorkflows.zip** file. This contains the workflow zip for this .
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will send a message to the endpoint URL, and review the IP address used in the request belongs to the IP Prefix associated with the NAT Gateway 

</details>

***

### Scenario 3: Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with an SFTP-enabled Storage Account
🧱 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario3File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario3File1.json)  |

<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + Subnet
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Selected networks to VNET/Subnet)
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - Storage Account #2 that acts as an SFTP Server

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the SFTP server on the Storage Account and generating a password for the local user
1. Navigate to Storage Account #2 > Settings > SFTP. On the local user you created, under **Authentication Method**, click on **Configure**.
2. Click on SSH Password > Next > Save.
3. Make a note of the generated password.

#### Step 3: Finish setting up the Logic App, storing the SFTP password, and deploying the workflows for end-to-end testing
1. In the Logic App Standard, navigate to **Environment Variables**, search for the **Sftp_password** app setting and paste the value you copied from **Step 2.**
2. On this GitHub repository, navigate to the **Workflows** folder.
3. Download the **sftpWorkflows.zip** file. This contains the workflow zip for this scenario.
4. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and trigger on a file respectively.

</details>

***

### Scenario 4: Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with Private Endpoint-enabled Service Bus Namespace
🧱 | 🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario4File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario4File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>
 
  - Virtual Network + 2 Subnets (1 for Logic App, 1 for Service Bus)
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Selected networks to VNET/Subnet)
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - Deploys a Service Bus Namespace and queue, set to Disabled Public Access
  - Deploys a Private Endpoint, Private DNS Zone, and attaches it to the Service Bus subnet.
</details>


<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the Logic App

1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **servicebusWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will send a message and trigger on a message respectively.

</details>

***

### Scenario 5: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity
🔒

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario5File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario5File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 2 Subnets (1 for Logic App, 1 for Storage)
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]

</details>

***

### Scenario 6: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM
🔒

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario6File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario6File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine)
  - User-Assigned Managed Identity
  - Windows Virtual Machine, with Networking-related components (NSG, NIC, Public IP)
  - Azure Bastion (for connecting to Virtual Machine within Azure Portal)
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]

</details>

***

### Scenario 7: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with an SFTP-enabled Storage Account
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario7File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario7File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 2 for Storage)
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - 2 Storage Accounts (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - Storage Account #2 that acts as an SFTP Server

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the SFTP server on the Storage Account and generating a password for the local user
1. Navigate to Storage Account #2 > Settings > SFTP. On the local user you created, under **Authentication Method**, click on **Configure**.
2. Click on SSH Password > Next > Save.
3. Make a note of the generated password.

#### Step 3: Finish setting up the Logic App, storing the SFTP password, and deploying the workflows for end-to-end testing
1. In the Logic App Standard, navigate to **Environment Variables**, search for the **Sftp_password** app setting and paste the value you copied from **Step 2.**
2. On this GitHub repository, navigate to the **Workflows** folder.
3. Download the **sftpWorkflows.zip** file. This contains the workflow zip for this scenario.
4. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and trigger on a file respectively.

</details>

***

### Scenario 8: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with Private Endpoint-enabled Premium-tier Service Bus Namespace
🔒

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario8File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario8File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for Service Bus)
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - Deploys a Service Bus Namespace and queue, set to Disabled Public Access
  - Deploys a Private Endpoint, Private DNS Zone, and attaches it to the Service Bus subnet.


</details>

***

### Scenario 9: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM, and File Share mounted/integrated with Logic App
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario9File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario9File1.json)  |
| [Bicep](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/Bicep/Scenario9File1.bicep) | [See Bicep Deploy Instructions](https://github.com/kaly-d/InternalARMTemplates/blob/main/README.md#-bicep) |

<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine)
  - User-Assigned Managed Identity
  - Windows Virtual Machine, with Networking-related components (NSG, NIC, Public IP)
  - Azure Bastion (for connecting to Virtual Machine within Azure Portal)
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - File Share (folder with test file) on the Windows VM with corresponding mount on Logic App

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the Logic App by deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **fileshareWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will list the file in the file share.

</details>


***

### Scenario 10: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM, and File Share mounted/integrated with Logic App (⚠️ with Auto-Shutdown feature)
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario10File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario10File1.json)  |
| [Bicep](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/Bicep/Scenario10File1.bicep) | [See Bicep Deploy Instructions](https://github.com/kaly-d/InternalARMTemplates/blob/main/README.md#-bicep) |

<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine)
  - User-Assigned Managed Identity
  - Windows Virtual Machine, with Networking-related components (NSG, NIC, Public IP)
  - Auto-Shutdown of VM feature enabled (shutdown time configurable) 
  - Azure Bastion (for connecting to Virtual Machine within Azure Portal)
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - File Share (folder with test file) on the Windows VM with corresponding mount on Logic App

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the Logic App by deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **fileshareWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will list the file in the file share.

</details>


***

### Scenario 11: Logic App Standard hosted on Firewall-enabled Storage Account with User-Assigned Managed Identity, integrated with a SQL Server with Public Access set to Selected networks and IPs
🧱 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario11File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario11File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + Subnet
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (and whitelists subnets via selected networks to VNET/Subnet)
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - SQL Server (and whitelists subnets via selected networks to VNET/Subnet)
  - SQL Database (Pre-configured data)

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the SQL server

1. Navigate to the SQL Server > Networking.
2. Whitelist your Client IP on the SQL Firewall

#### Step 3: Assign the User-Identity permissions on the SQL Database and enable Change Tracking for the Database and Table

1. On the SQL Database, go to **Query editor** and run the following commands.

```SQL
CREATE USER [YOUR-USER-ASSIGNED-IDENTITY-NAME]
FROM EXTERNAL PROVIDER
WITH OBJECT_ID = '[YOUR-USER-ASSIGNED-IDENTITY-OBJECT-ID]';
ALTER ROLE db_datareader ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
ALTER ROLE db_datawriter ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
ALTER ROLE db_owner ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
```

🔗 See here for a list of database roles: [Database Roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles?view=sql-server-ver17#fixed-database-roles)

2. Run the following commands to enable tracking on the database and the table. In this lab, the SQL table is pre-defined since the database is pre-populated. 

```SQL
ALTER DATABASE [YOUR-DATABASE-NAME]
SET CHANGE_TRACKING = ON
```
```SQL
ALTER TABLE [SalesLT].[Customer]
ENABLE CHANGE_TRACKING;
```

#### Step 4: Finish setting up the Logic App and deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **sqlWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and trigger on a SQL Database row respectively. The table and row information is also pre-configured in the workflows, so no additional edits to the workflows are required.

</details>

***

### Scenario 12: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows SQL VM and Private Endpoint-enabled SQL Server/Database and User-Assigned Managed Identity authentication
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario12File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario12File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 4 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine, 1 for SQL)
  - User-Assigned Managed Identity
  - Windows Virtual Machine, with Networking-related components (NSG, NIC, Public IP)
  - Azure Bastion (for connecting to Virtual Machine within Azure Portal)
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - SQL Server (with Private Endpoint-related components)
  - SQL Database (Pre-configured data)
  - [Authenticates the User-Assigned Managed Identity on SQL Server]

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the Logic App and deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **sqlWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and trigger on a SQL Database row respectively.

</details>

***
### Scenario 13: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Windows VM hosting MSMQ Server
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario13File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario13File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine)
  - User-Assigned Managed Identity
  - Windows Virtual Machine, with Networking-related components (NSG, NIC, Public IP)
  - Azure Bastion (for connecting to Virtual Machine within Azure Portal)
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]

</details>

<details>
  <summary>📚 See Additional Deployment Instructions</summary>

#### Step 1: Deploy the above template

#### Step 2: Add/Confirm Bastion Connectivity
1. Review the Network settings of the VM, and ensure there is an allow rule to Bastion/VM. For example:
```text
Priority: 103
Name: Allow-Bastion-To-VM
Port: 22,3389
Protocol: Any
Source IP: 168.63.129.16
Destination IP: 10.0.2.0/24
Rule: Allow
```

3. Connect to the VM via Bastion (enter your username and password)

#### Step 3: Set up the VM to have the MSMQ Server/Broker services running
1. Install .NET 8
```powershell
$installer = "$env:TEMP\dotnet-hosting-8.0.0-win.exe"
$url = "https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/8.0.0/dotnet-hosting-8.0.0-win.exe"

Write-Host "Downloading ASP.NET Core 8.0.0 Hosting Bundle..."
Invoke-WebRequest -Uri $url -OutFile $installer

Write-Host "Installing ASP.NET Core 8.0.0 Hosting Bundle..."
Start-Process -FilePath $installer `
    -ArgumentList "/install /quiet /norestart" `
    -Wait

Write-Host "Installation complete."
dotnet --list-runtimes
```

2. Install MSMQ
```powershell
Install-WindowsFeature MSMQ-Server
```

3. Download and extract broker package
```powershell
$ver = "1.2.2"
$pkg = "Microsoft.Azure.Workflows.MsmqBroker"
$dst = "C:\Services\MsmqBroker"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
 
Invoke-WebRequest -Uri "https://www.nuget.org/api/v2/package/$pkg/$ver" -OutFile "$env:TEMP\$pkg.$ver.nupkg"



$source = "$env:TEMP\$pkg.$ver.nupkg"
$zip = "$env:TEMP\$pkg.$ver.zip"
$destination = "$env:TEMP\$pkg.$ver"

Copy-Item -LiteralPath $source -Destination $zip
Expand-Archive -LiteralPath $zip -DestinationPath $destination -Force

Copy-Item "$env:TEMP\$pkg.$ver\tools\*" $dst -Recurse -Force
```

4. Create a Windows Service and start MSMQ and MSMQBroker
```powershell
New-Service -Name 'MsmqBroker' `
  -DisplayName 'Logic Apps MSMQ Broker' `
  -BinaryPathName '"C:\Services\MsmqBroker\Microsoft.Azure.Workflows.MsmqBroker.Package.exe"' `
  -StartupType Automatic

Start-Service -Name 'MsmqBroker'
Get-Service -Name 'MsmqBroker'

Get-Service -Name MSMQ, MsmqBroker
```

5. Open firewall port for broker
```powershell
New-NetFirewallRule -DisplayName "Allow MSMQ Broker 5050" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 5050
```

6. Check host health
```powershell
Invoke-RestMethod http://localhost:5050/api/admin/health
```

7. Create a Private Queue
```powershell
New-MsmqQueue -Name "LogicAppQueue" -QueueType Private
```

#### Step 4: Provide access to the subscriber
1. On the VM, navigate to
	Computer Management > Services and Applications > Message Queuing > Private Queues > Queue properties > Security > Group or user names: > Everyone
2. Grant
```text
Receive Message
Peek message
Get Properties
```
#### Step 5: Finish setting up the Logic App by deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **msmqWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows by sending and receiving an MSMQ message.

</details>

***

### Scenario 14: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Private Endpoint-enabled Key Vault and User/System-Assigned Managed Identity authentication
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario14File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario14File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 4 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine, 1 for Key Vault)
  - User-Assigned Managed Identity
  - Azure Key Vault
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for Key Vault, File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for Key Vault, File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for Key Vault, File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - [Authenticates the User-Assigned Managed Identity & System-Assigned Managed Identity on Key Vault]

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the Logic App and deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **keyVaultWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and list secret on the Key Vault respectively.

</details>

***

### Scenario 15: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, with an app setting stored in an Azure Key Vault secret 

🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario15File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario15File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 4 Subnets (1 for Logic App, 1 for Storage, 1 for Virtual Machine, 1 for Key Vault)
  - User-Assigned Managed Identity
  - Azure Key Vault
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for Key Vault, File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for Key Vault, File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for Key Vault, File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - [Authenticates the User-Assigned Managed Identity & System-Assigned Managed Identity on Key Vault]

</details>

***

### Scenario 16: Logic App Standard hosted on Private Endpoint-enabled Storage Account with User-Assigned Managed Identity, integrated with a Private Endpoint-enabled SQL Server/Database and AAD/Entra ID authentication (your User ID)
🔒 | 🗂️

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Standard/ARM/Scenario16File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Standard%2FARM%2FScenario16File1.json)  |


<details>
  <summary>🔎 What's Included In This Deployment</summary>

  - Virtual Network + 3 Subnets (1 for Logic App, 1 for Storage, 1 for SQL)
  - User-Assigned Managed Identity
  - App Service Plan (WS1 SKU)
  - Storage Account (Public Access Disabled)
  - Private DNS Zones for File, Blob, Queue, and Table Services
  - Virtual Network Links for VNET and Private DNS Zones
  - Private Endpoints for File, Blob, Queue, and Table Services
  - Private DNS Zone Groups for File, Blob, Queue, and Table Services
  - [Grant UAMI permissions on Storage]
  - Logic App Standard (hosted on WS1)
  - [Associates Logic App Standard with VNET/subnet]
  - SQL Server (with Private Endpoint-related components)
  - SQL Database (Pre-configured data)
  - [Authenticates the User-Assigned Managed Identity on SQL Server]
</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>

#### Step 1: Deploy the above template

#### Step 2: Finish setting up the SQL server

1. Navigate to the SQL Server > Networking.
2. Whitelist your Client IP on the SQL Firewall

#### Step 3: Assign the User-Identity permissions on the SQL Database and enable Change Tracking for the Database and Table

1. On the SQL Database, go to **Query editor** and run the following commands.

```SQL
CREATE USER [YOUR-USER-ASSIGNED-IDENTITY-NAME]
FROM EXTERNAL PROVIDER
WITH OBJECT_ID = '[YOUR-USER-ASSIGNED-IDENTITY-OBJECT-ID]';
ALTER ROLE db_datareader ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
ALTER ROLE db_datawriter ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
ALTER ROLE db_owner ADD MEMBER [YOUR-USER-ASSIGNED-IDENTITY-NAME];
```

🔗 See here for a list of database roles: [Database Roles](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/database-level-roles?view=sql-server-ver17#fixed-database-roles)

2. Run the following commands to enable tracking on the database and the table. In this lab, the SQL table is pre-defined since the database is pre-populated. 

```SQL
ALTER DATABASE [YOUR-DATABASE-NAME]
SET CHANGE_TRACKING = ON
```
```SQL
ALTER TABLE [SalesLT].[Customer]
ENABLE CHANGE_TRACKING;
```

#### Step 4: Finish setting up the Logic App and deploying the workflows for end-to-end testing
1. On this GitHub repository, navigate to the **Workflows** folder.
2. Download the **sqlWorkflows.zip** file. This contains the workflow zip for this scenario.
3. In the same folder, see the **README.md** for instructions on deploying the zip file to your Logic App, using AZ CLI.

☑️ Once the workflows have been deployed, test your workflows which will create and trigger on a SQL Database row respectively. The table and row information is also pre-configured in the workflows, so no additional edits to the workflows are required.

</details>

***

## ② Logic App Consumption

### Scenario 1: Logic App Consumption connected to a Logic App Custom Connector
🌐

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Consumption/ARM/Scenario1File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Consumption%2FARM%2FScenario1File1.json)  |

<details>
  <summary>🔎 What's Included In This Deployment</summary>
  
  - Logic App Custom Connector with 2 actions (1 GET, 1 POST) to invoke Public Endpoint API for testing
  - API Connection to Logic App Custom Connector
  - Logic App Consumption configured with both actions to invoke Public Endpoint

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>
  
#### Step 1: Generate unique URL
1. Navigate to this URL to generate a custom endpoint **webhook.site**
2. Your unique URL will look something like: https://webhook.site/abcdefgh-ijkl-mnop-qrst-uvwxyzabcdef.
3. Make a note of the **basePath** which is the '**/**' and '**ID**' from your URL. For example: **/abcdefgh-ijkl-mnop-qrst-uvwxyzabcdef**

#### Step 2: Deploy the above template

⚠️ In the **basePath** parameter, replace the basePath with the value you stored from Step 1.

☑️ Your Logic App is ready for testing/running

</details>

***
### Scenario 2: Logic App Consumption with HTTP Trigger
🌐

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [Terraform](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Consumption/Terraform/Scenario2File1.tf)  | [See Terraform Deploy Instructions](https://github.com/kaly-d/InternalARMTemplates/blob/main/README.md#%F0%9D%95%8B-terraform) | 

<details>
  <summary>🔎 What's Included In This Deployment</summary>
  
  - New Resource Group
  - Logic App Consumption configured with both to invoke Public Endpoint

</details>


***
### Scenario 3: Logic App Consumption with Sentinel integration and Sentinel Workspace
🌐

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Consumption/ARM/Scenario3File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Consumption%2FARM%2FScenario3File1.json)  |

<details>
  <summary>🔎 What's Included In This Deployment</summary>
  
  - Log Analytics Workspace
  - Sentinel solution attached to Log Analytics Workspace
  - API Connection for Logic App connectivity to Sentinel via Managed Identity authentication
  - Logic App Consumption configured with Sentinel Incident trigger and Sentinel-based actions

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>
  
#### Step 1: Deploy the above template
#### Step 2: Generate a Sentinel Incident
1. Navigate to this Microsoft Sentinel in the Azure Portal
2. Find your Azure Sentinel workspace
3. Navigate to Incidents and click "Create incident (Preview)" with any Title, Description, Severity, Status, etc.

#### Step 2: Trigger the playbook

1. Click on the incident created in Step 1, and select **Actions** > **Run playbook** > and **Run** the Logic App that was deployed
2. Validate that the Logic App was triggered by reviewing the Run History

☑️ Your Logic App is ready for testing/running

</details>

***
### Scenario 4: Logic App Consumption with Teams integration 

| Deployment File | Quick Deploy |
| :-------------: | :-------------: |
| [ARM](https://github.com/kaly-d/InternalARMTemplates/blob/main/Logic%20App%20Consumption/ARM/Scenario4File1.json)  | [![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fkaly-d%2FInternalARMTemplates%2Frefs%2Fheads%2Fmain%2FLogic%2520App%2520Consumption%2FARM%2FScenario4File1.json)  |

<details>
  <summary>🔎 What's Included In This Deployment</summary>
  
  - Logic App Consumption with Teams connector (Post adaptive card action)
  - Teams API connection

</details>

<details>
  <summary><b>📚 See Additional Deployment Instructions ⚠️</b></summary>
  
#### Step 1: Deploy the above template
#### Step 2: Authorize the Teams connection
1. Navigate to the API connection in the Azure Portal
2. Under **Edit API connection**, click **Authorize** to establish a connection to your O365 account, and click **Save**.

#### Step 3: Trigger the Logic App

☑️ Your Logic App is ready for testing/running

</details>

***

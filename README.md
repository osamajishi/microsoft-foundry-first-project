# Setting Up Microsoft Foundry Projects and Endpoints

Hands-on Azure laboratory demonstrating Microsoft Foundry fundamentals: creating a Foundry resource and project, opening the project in the Microsoft Foundry portal, reviewing the project home with its API key and project and Azure OpenAI endpoints, and validating the provisioned Foundry resources and projects in the Azure portal resource group.

---

## 1. Architecture & Provisioned Resources

### Core Infrastructure Topology

| Resource Type | Resource Name | Specification / Tier | Region / Location |
| :--- | :--- | :--- | :--- |
| **Foundry Resource** | `foundry1390` | API kind `AIServices`, SKU `S0`, system-assigned managed identity, status Succeeded | Australia East |
| **Foundry Project** | `Project` | Default project created with the `foundry1390` resource, system-assigned managed identity | Australia East |
| **Foundry Resource** | `aihubtesting-resources` | API kind `AIServices`, SKU `S0`, system-assigned managed identity | Australia East |
| **Foundry Project** | `aihubtesting` | Project under `aihubtesting-resources`, system-assigned managed identity | Australia East |
| **Resource Group** | Lab resource group (name not shown in the screenshots) | 1 succeeded deployment, containing both Foundry resources and both projects | East US (resources in Australia East) |

### Foundry Configuration

| Setting | Value |
| :--- | :--- |
| API kind | `AIServices` |
| SKU | `S0` |
| Project management | Allowed (`allowProjectManagement`) |
| Managed identity | System-assigned on both resources and both projects |
| Public network access | Enabled |
| Local authentication | Not disabled (`disableLocalAuth` is false) |
| Network ACL default action | Allow |
| Custom subdomain | Matches each resource name |
| Default projects | `Project` for `foundry1390`, `aihubtesting` for `aihubtesting-resources` |
| Project endpoint shown in the portal | `https://aihubtesting-resources.services.ai.azure.com/api` |
| Azure OpenAI endpoint shown in the portal | `https://aihubtesting-resources.openai.azure.com/openai` |
| Responsible AI policies | `Microsoft.Default`, `Microsoft.DefaultV2`, `Microsoft.MAIDefault` and `Microsoft.ACSDefault` on each resource, content filter mode Blocking |
| Defender for AI settings | Disabled on both resources |

The exported Azure Resource Manager template for the resource group is included in this repository as [`template.json`](template.json). It contains the two Foundry resources, their two projects, and their responsible AI policy and Defender for AI child resources. It contains no model deployment, so this lab validates the Foundry resource and project setup rather than a deployed model or agent.

---

## 2. Step-by-Step Implementation

### Step 1: Review the Foundry Resource

Opened the `foundry1390` Foundry resource in the Azure portal and reviewed the Overview essentials. The resource showed API kind `AIServices`, location `australiaeast` and status Succeeded, with a link to view its endpoints and a Go to Foundry portal action for building apps and agents in Foundry.

![Foundry Resource Overview](images/01-foundry-resource-overview.png)

*The `foundry1390` Foundry resource overview showing API kind `AIServices`, Australia East location and Succeeded status.*

---

### Step 2: Open the Project in the Microsoft Foundry Portal

In the Microsoft Foundry portal, opened All resources. The list showed 1 resource: the `Project` project with parent resource `foundry1390` in the Australia East region, confirming the first project was created under the Foundry resource.

![Project in Foundry Portal](images/02-project-in-foundry-portal.png)

*The Microsoft Foundry portal All resources list showing the `Project` project under the `foundry1390` parent resource in Australia East.*

---

### Step 3: Review the Project Home and Endpoints

Opened the `aihubtesting` project home in the Microsoft Foundry portal. The Welcome page offered Build an agent and Use a model, and showed the project API key masked, the project endpoint `https://aihubtesting-resources.services.ai.azure.com/api` and the Azure OpenAI endpoint `https://aihubtesting-resources.openai.azure.com/openai`, confirming the project was ready to build agents and deploy models. The featured models shown on this page are catalog suggestions; no model deployment is shown in the screenshots or recorded in the template.

![Foundry Project Home and Endpoints](images/03-foundry-project-home-and-endpoints.png)

*The `aihubtesting` project home showing the masked API key, project endpoint and Azure OpenAI endpoint, with Build an agent and Use a model options.*

---

### Step 4: Review the Resource Group

Reviewed the lab resource group in the Azure portal. It showed 1 succeeded deployment and contained four resources in Australia East: the `aihubtesting-resources` and `foundry1390` Foundry resources, and the `aihubtesting` and `Project` Foundry projects, while the resource group itself was located in East US.

![Resource Group Resources](images/04-resource-group-resources.png)

*The resource group containing both Foundry resources and both Foundry projects in Australia East with 1 succeeded deployment.*

---

## 3. Validation Summary

- The `foundry1390` Foundry resource showed API kind `AIServices`, Australia East location and Succeeded status in the Azure portal.
- The Microsoft Foundry portal listed the `Project` project under the `foundry1390` parent resource in Australia East.
- The `aihubtesting` project home loaded in the Foundry portal with its masked API key, project endpoint and Azure OpenAI endpoint displayed.
- Both Foundry resources use SKU `S0` with system-assigned managed identities and project management allowed, as recorded in the exported template.
- The resource group showed 1 succeeded deployment containing both Foundry resources and both projects in Australia East.
- No model deployment or agent is claimed, because none is shown in the screenshots or recorded in the template.

---

## 4. Skills Demonstrated

- Microsoft Foundry resource creation and review in the Azure portal
- Foundry project creation and navigation in the Microsoft Foundry portal
- Azure AI Services (`AIServices`) resource configuration and SKU selection
- Project endpoint and Azure OpenAI endpoint identification
- API key handling with masked display in the portal
- System-assigned managed identity configuration for AI resources and projects
- Responsible AI content filtering policies and Defender for AI settings review
- Resource group validation of provisioned AI resources
- Azure Resource Manager template export

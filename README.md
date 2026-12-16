# ☁️ Lab 01: Hosting a Static Website on Azure Blob Storage

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen?style=for-the-badge)
![Time](https://img.shields.io/badge/Time-~30_min-blue?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free_Tier-success?style=for-the-badge)

> Deploying a public website on Azure **without building or managing a server**, using Azure Blob Storage's static website feature.

**Completed by:** Jassiel Alvarez  
**Lab guide by:** Jhante Charles

---

## 📑 Table of Contents

1. [Objective](#-1-objective)
2. [Architecture](#%EF%B8%8F-2-architecture)
3. [Skills Demonstrated](#-3-skills-demonstrated)
4. [Prerequisites](#-4-prerequisites)
5. [Naming Convention](#%EF%B8%8F-5-naming-convention)
6. [Step-by-Step Deployment](#-6-step-by-step-deployment)
7. [Validation](#-7-validation)
8. [Security Considerations](#-8-security-considerations)
9. [Troubleshooting](#-9-troubleshooting)
10. [Clean Up](#-10-clean-up)
11. [Bonus: Deploy with Azure CLI](#-11-bonus-deploy-with-azure-cli)
12. [Key Takeaways](#-12-key-takeaways)

---

## 🎯 1. Objective

Deploy a public-facing website using **Azure Blob Storage static website hosting**.

This lab introduces:

- **PaaS (Platform as a Service):** Azure runs the infrastructure (servers, patching, scaling), so I only manage the content.
- **Serverless hosting:** there are no VMs (Virtual Machines) or web servers to build, secure, or maintain.
- **Azure resource organization:** using Resource Groups and a consistent naming convention.

---

## 🏗️ 2. Architecture

```mermaid
flowchart LR
    visitor["👤 Website Visitor<br/>(Any Web Browser)"]
    admin["🧑‍💻 Admin (Me)<br/>Azure Portal"]

    subgraph azure["☁️ Azure Subscription"]
        subgraph rg["📦 Resource Group: rg-lab01-jassiel  |  East US"]
            subgraph sa["🗄️ Storage Account: stlab01jassiel  |  Standard / LRS"]
                endpoint["🌐 Static Website Endpoint<br/>https://stlab01jassiel.z13.web.core.windows.net"]
                web["📁 $web Container<br/>(created automatically)"]
                files["📄 index.html<br/>📄 404.html"]
            end
        end
    end

    visitor -- "1. HTTPS request" --> endpoint
    endpoint -- "2. Reads site files" --> web
    web --- files
    endpoint -- "3. Returns web page" --> visitor
    admin -- "Uploads site files" --> web
```

### How it works

| Component | Role |
|---|---|
| **Resource Group** | A logical folder that holds every resource for this lab, so it can all be deleted at once. |
| **Storage Account** | The Azure service that stores the website files. Standard performance with LRS (Locally Redundant Storage) is the cheapest option. |
| **`$web` container** | A special container Azure creates when static website hosting is turned on. Only files in here are served as the website. |
| **Static website endpoint** | The public URL (`*.web.core.windows.net`) that visitors use to reach the site over HTTPS. |

### Request flow

1. A visitor opens the **static website endpoint** URL in their browser.
2. Azure looks for the requested file in the **`$web`** container (for example `index.html`).
3. Azure returns the file. If the file doesn't exist, it returns **`404.html`** instead.

---

## 🧠 3. Skills Demonstrated

- Creating and organizing Azure resources with **Resource Groups**
- Provisioning an **Azure Storage Account** and choosing performance and redundancy options
- Configuring **static website hosting** on Blob Storage
- Uploading content to a **blob container**
- Applying a **naming convention** for consistent, repeatable deployments
- Troubleshooting common deployment errors
- **Cost control** by cleaning up resources after the lab

---

## ✅ 4. Prerequisites

- [ ] An active **Azure subscription** (Free Tier works)
- [ ] Access to the **Azure Portal**: <https://portal.azure.com>
- [ ] A basic text editor (Notepad, TextEdit, or VS Code)

---

## 🏷️ 5. Naming Convention

Using the same names every time makes the lab easy to repeat and easy to clean up.

| Resource | Pattern | Value used in this lab |
|---|---|---|
| Resource Group | `rg-lab01-[yourname]` | `rg-lab01-jassiel` |
| Location | — | `East US` |
| Storage Account | `stlab01[yourname]` | `stlab01jassiel` |

> ⚠️ **Storage account names** must be **globally unique** across all of Azure, **3–24 characters**, and use **only lowercase letters and numbers**.

---

## 🛠️ 6. Step-by-Step Deployment

### 🟢 Phase 1: Create the Resource Group

1. Sign in to the **Azure Portal**: <https://portal.azure.com>.
2. In the top search bar, search for **Resource groups**.
3. Click **+ Create**.
4. On the **Basics** tab:
   - **Subscription:** select your subscription
   - **Resource group:** `rg-lab01-[yourname]`
   - **Region:** `(US) East US`
5. Click **Review + create**, then **Create**.

<!-- 📸 Screenshot: ![Resource group created](screenshots/01-resource-group.png) -->

---

### 🔵 Phase 2: Create the Storage Account

1. Search for **Storage accounts**.
2. Click **+ Create**.
3. On the **Basics** tab:
   - **Resource group:** `rg-lab01-[yourname]`
   - **Storage account name:** `stlab01[yourname]`
   - **Region:** `(US) East US`
   - **Performance:** `Standard`
   - **Redundancy:** `Locally-redundant storage (LRS)` (cheapest option for labs)
4. Click **Review + create**, wait for validation to pass, then click **Create**.
5. When deployment finishes (about 30 seconds), click **Go to resource**.

<!-- 📸 Screenshot: ![Storage account settings](screenshots/02-storage-account.png) -->

---

### 🟣 Phase 3: Enable Static Website Hosting

1. In the Storage Account's left menu, under **Data management**, click **Static website**.
2. Switch **Static website** to **Enabled**.
3. **Index document name:** `index.html`
4. **Error document path:** `404.html`
5. Click **Save**.
6. Copy the **Primary endpoint** URL that appears. This is the website's public address.
   - Example: `https://stlab01jassiel.z13.web.core.windows.net/`

<!-- 📸 Screenshot: ![Static website enabled](screenshots/03-static-website.png) -->

---

### 🟡 Phase 4: Create the Website Files

Create a file named **`index.html`**:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Jassiel Alvarez</p>
</body>
</html>
```

*(Optional)* Create a file named **`404.html`** so visitors see a friendly page when something isn't found:

```html
<!DOCTYPE html>
<html>
<head><title>Page Not Found</title></head>
<body style="font-family: sans-serif; text-align: center; margin-top: 50px;">
    <h1>404 - Page Not Found</h1>
    <p>That page doesn't exist. <a href="/">Go back home</a>.</p>
</body>
</html>
```

---

### 🟠 Phase 5: Upload the Content

1. In the Storage Account's left menu, under **Data storage**, click **Containers**.
2. Open the **`$web`** container (Azure created it automatically in Phase 3).
3. Click **Upload**.
4. Select **`index.html`** (and **`404.html`** if you made it).
5. Click **Upload**.

<!-- 📸 Screenshot: ![Files in $web container](screenshots/04-upload.png) -->

---

## 🔍 7. Validation

1. Open a new browser tab.
2. Paste the **Primary endpoint** URL from Phase 3 and press **Enter**.
3. ✅ **Expected result:** the page shows **"Hello from the Cloud!"**
4. ✅ **Test the error page:** add `/doesnotexist` to the end of the URL. You should see the custom **404** page.

<!-- 📸 Screenshot: ![Live website](screenshots/05-live-site.png) -->

---

## 🔐 8. Security Considerations

Even a simple static site is a **public-facing** resource, so it's worth knowing what is exposed and how it's protected.

| Area | What to know | Recommendation |
|---|---|---|
| **Public exposure** | Everything in the `$web` container can be read by **anyone on the internet**. | Never upload secrets, API keys, credentials, or internal documents to `$web`. |
| **Encryption in transit** | The default `*.web.core.windows.net` endpoint supports HTTPS. | Keep **Secure transfer required** enabled and set **Minimum TLS (Transport Layer Security) version** to **1.2**. |
| **Anonymous blob access** | The static website endpoint serves `$web` content even when anonymous access to blob containers is turned off. | Leave **Allow Blob anonymous access** **disabled** so the other containers in the account stay private. |
| **Access to manage the site** | Anyone with write access to the storage account can change the website. | Use **least privilege** with Azure **RBAC (Role-Based Access Control)** and protect admin accounts with **MFA (Multi-Factor Authentication)**. |
| **Account keys** | Storage account access keys give full control of the account. | Don't share or commit keys to GitHub. Rotate them if they are ever exposed. |
| **Custom domains** | HTTPS on a custom domain is not supported by the static website endpoint alone. | Put **Azure Front Door** or a CDN (Content Delivery Network) in front of the site for custom-domain HTTPS and a WAF (Web Application Firewall). |
| **Accidental deletion** | Files can be deleted or overwritten by mistake. | Enable **blob soft delete** in production. |

---

## 🧯 9. Troubleshooting

| Issue | Likely cause | Fix |
|---|---|---|
| **404 – The requested content does not exist** | File name is wrong. Azure is **case-sensitive**. | Name the file exactly `index.html` (not `Index.html` or `index.txt`). |
| **404 – The requested content does not exist** | File was uploaded to the wrong container. | Upload the file to the **`$web`** container. |
| **Storage account name is already taken** | Names must be unique across **all of Azure**. | Add numbers to the end, e.g. `stlab01jassiel99`. |
| **Old version of the page still shows** | Browser cache. | Hard refresh (**Ctrl + F5**) or open the URL in a private window. |

---

## 🧹 10. Clean Up

Deleting the Resource Group deletes **everything** created in this lab and stops any charges.

1. Go to **Resource groups**.
2. Click **`rg-lab01-[yourname]`**.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.

---

## ⚡ 11. Bonus: Deploy with Azure CLI

The same lab in a few commands, useful for repeating the deployment quickly. Run these in **Azure Cloud Shell** (the `>_` icon in the portal) or a terminal where the **Azure CLI** is installed and you are signed in with `az login`.

> Put `index.html` and `404.html` in a folder named `site` before step 4.

```bash
# 1. Create the resource group (the folder that holds everything)
az group create --name rg-lab01-jassiel --location eastus

# 2. Create the storage account (Standard performance, LRS redundancy)
az storage account create --name stlab01jassiel --resource-group rg-lab01-jassiel --location eastus --sku Standard_LRS

# 3. Turn on static website hosting and set the home and error pages
az storage blob service-properties update --account-name stlab01jassiel --static-website --index-document index.html --404-document 404.html

# 4. Upload every file in the "site" folder to the $web container
az storage blob upload-batch --account-name stlab01jassiel --source ./site --destination '$web'

# 5. Show the public website URL
az storage account show --name stlab01jassiel --resource-group rg-lab01-jassiel --query "primaryEndpoints.web" --output tsv

# 6. Clean up: delete the resource group and everything in it
az group delete --name rg-lab01-jassiel --yes
```

> 💡 `'$web'` is in **single quotes** so the shell doesn't treat `$web` as a variable.

---

## 💡 12. Key Takeaways

- **Static websites don't need servers.** Blob Storage can host HTML, CSS, JavaScript, and images directly, with Azure handling availability and scaling.
- **Resource Groups make cleanup easy.** One delete removes every resource from the lab.
- **Naming conventions matter.** Consistent names make resources easy to find, repeat, and audit.
- **Public means public.** Anything in `$web` is visible to the internet, so treat it as a public folder.
- **Next steps:** add a custom domain with Azure Front Door, automate deployments with GitHub Actions, or rebuild this lab with Bicep/Terraform (Infrastructure as Code).

---

## 📂 Suggested Repository Structure

```
lab01-azure-static-website/
├── README.md
├── site/
│   ├── index.html
│   └── 404.html
└── screenshots/
    ├── 01-resource-group.png
    ├── 02-storage-account.png
    ├── 03-static-website.png
    ├── 04-upload.png
    └── 05-live-site.png
```

> 📸 To show screenshots, save them in the `screenshots/` folder and remove the `<!-- -->` around each screenshot line in this README.

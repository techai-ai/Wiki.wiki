# Databricks in Azure

## Open Azure Databricks from Azure Portal

To open Azure Databricks from the Azure Portal, follow these steps:

1. Go to Azure Portal using the link below:  
   https://portal.azure.com

2. In the top search bar, type **Azure Databricks**

3. Click **Azure Databricks** from the search results

![Azure Databricks Search](https://github.com/user-attachments/assets/8ed5ac34-afc0-4efd-8c3a-43bacc9bad33)

---

## Create Azure Databricks Workspace

After you click Azure Databricks from the search results, follow these steps to create a new Azure Databricks workspace.

**Azure Databricks Workspace** is a cloud-based working environment in Azure where you create and manage Databricks resources like:

- Notebooks  
- Clusters  
- Jobs  
- Workflows  
- Tables  
- Libraries  
- Machine learning experiments  

Azure Databricks Workspace is needed to create, manage, run, and collaborate on:

- Big data processing  
- ETL pipelines  
- Analytics  
- AI/ML workloads  
- Lakehouse architecture  

### In simple words:

Azure Databricks Workspace is the main place where you:
- Write code  
- Run Spark jobs  
- Process data  
- Build data pipelines  
- Work on analytics or machine learning projects  

---

You will land on the Azure Databricks service page.

1. Click **Create**

![Create Workspace](https://github.com/user-attachments/assets/94e5c720-1170-4a1d-88df-93300d47008a)

---

## Workspace Configuration

In this step, we configure the basic details required to create an Azure Databricks workspace, including:

- Subscription  
- Resource Group  
- Workspace Name  
- Region  
- Pricing Tier  
- Workspace Type  

One of the key decisions in this screen is selecting the **Workspace Type**, where Azure Databricks provides two options.

---

## Serverless Workspace

When **Serverless** is selected:

- No infrastructure setup is required  
- Databricks automatically manages compute resources  
- Default storage and compute are provisioned by Databricks  
- Clusters are not manually created for most workloads  
- Compute starts instantly when a job or notebook runs and stops automatically after execution  

### 👉 This option is best for:

- Beginners and learning  
- Quick development and testing  
- SQL and notebook-based workloads  
- Teams that do not want to manage clusters  

---

## Hybrid Workspace

When **Hybrid** is selected:

- Both Serverless compute and Classic (user-managed) compute are available  
- You can choose when to use serverless and when to create your own clusters  
- More flexibility and control over infrastructure  

### 👉 This option is best for:

- Production environments  
- Custom Spark jobs and ETL pipelines  
- Advanced networking (VNet, private access)  
- Scenarios requiring full control over clusters and configurations  

<img width="1010" height="840" alt="image" src="https://github.com/user-attachments/assets/a0f59e60-ab97-47c0-8368-3a005de94bbf" />

I have selected **Serverless** for learning purpose.

After selecting Serverless and proceeding, we are taken to the **Networking configuration** page.

---

## Networking Configuration

In this step, we configure how the Azure Databricks workspace connects to networks, whether it is public, private, or secured.

This section controls:

- Network security
- Public vs private access
- VNet (Virtual Network) integration
- Private endpoints

---
## Networking Configuration (Simple Explanation)

In this step, we decide how secure and accessible our Databricks workspace will be.

---

### Secure Cluster Connectivity (No Public IP)

**Option Selected: Yes**

- Clusters do not have public IP addresses  
- They are not exposed to the internet  
- Communication happens securely within Azure  

👉 This improves security and is recommended for production environments.

---

### Deploy in Your Own Virtual Network (VNet)

**Option Selected: No**

When set to **No**:

- Azure Databricks manages networking automatically  
- No need to create VNets or subnets  

When set to **Yes**:

- You must create and manage your own VNet  
- You get full control over networking and security  

👉 For learning, keeping this as **No** is recommended.

---

### Allow Public Network Access

**Option Selected: Enabled**

When Enabled:

- Workspace can be accessed over the internet  
- Easy to use and access from browser  

When Disabled:

- Only private network access is allowed  
- Requires private endpoints  

👉 Enabled is suitable for learning and development.

---

### Required NSG Rules (Network Security Group)

**Option Selected: All Rules**

- Allows all required network traffic  
- Ensures Databricks services work properly  

👉 Recommended to keep default settings.

---

### Private Endpoints

- Not configured in this setup  

Private endpoints provide:

- Private connection to Databricks workspace  
- No exposure to public internet  

👉 Not required for learning setups.

---

## Summary of Configuration

| Setting | Selected Value | Purpose |
|--------|---------------|--------|
| Secure Cluster Connectivity | Yes | No public IP for clusters |
| VNet Injection | No | Databricks-managed network |
| Public Network Access | Enabled | Allows internet access |
| NSG Rules | All Rules | Default connectivity |
| Private Endpoints | Not configured | No private access |

---

## Final Understanding

In this step, we define:

- Security level of the workspace  
- How users access the workspace  
- Whether it is public or private  

---

### Learning Setup


<img width="1862" height="843" alt="image" src="https://github.com/user-attachments/assets/301ff043-9d28-4ac6-bbdc-faf685a0cdea" />


<img width="1322" height="850" alt="image" src="https://github.com/user-attachments/assets/09d7f0b1-d823-4215-8d08-588473b908ea" />


<img width="1077" height="852" alt="image" src="https://github.com/user-attachments/assets/b71918ee-ce39-4436-a9af-7270cfddd651" />


<img width="1670" height="225" alt="image" src="https://github.com/user-attachments/assets/a55cd767-f089-4db9-9cb2-3ab602055a33" />


<img width="1778" height="333" alt="image" src="https://github.com/user-attachments/assets/0a1056a8-fefb-4609-9b78-ec196ce69584" />


<img width="1495" height="922" alt="image" src="https://github.com/user-attachments/assets/5998155c-ce8e-4b00-bd3f-e471505051df" />


<img width="631" height="912" alt="image" src="https://github.com/user-attachments/assets/7550040f-8b2b-4e6e-8d2d-9ff60947370c" />

<img width="728" height="905" alt="image" src="https://github.com/user-attachments/assets/52e36b80-238c-4009-8738-ef16311eac3c" />


<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/50bcaba8-a98e-4276-a84a-717b7d1a87a3" />


<img width="1908" height="856" alt="image" src="https://github.com/user-attachments/assets/342d4366-51c5-499a-90c4-095ba9e0ede3" />


<img width="1862" height="852" alt="image" src="https://github.com/user-attachments/assets/221a0cef-dd8f-4e44-b9e1-1e6b112469d3" />


<img width="1490" height="887" alt="image" src="https://github.com/user-attachments/assets/3c45b0ec-1042-44b0-af63-fa2f2ace0842" />


<img width="1497" height="907" alt="image" src="https://github.com/user-attachments/assets/23cfcf3c-e33d-43fe-86be-1dc44e5229b1" />


<img width="1513" height="908" alt="image" src="https://github.com/user-attachments/assets/d1c472e6-b386-48ae-92a2-e5ba59be4477" />


<img width="1890" height="848" alt="image" src="https://github.com/user-attachments/assets/8ce18e27-8740-433c-8e8f-f00ad95952f7" />


<img width="1902" height="815" alt="image" src="https://github.com/user-attachments/assets/a98a4cb9-a290-4236-b8f6-d22a4ce8f522" />


<img width="1913" height="815" alt="image" src="https://github.com/user-attachments/assets/13959f97-00c3-4b8a-af93-74e44329ef05" />


<img width="1516" height="912" alt="image" src="https://github.com/user-attachments/assets/cc12c497-6959-47a3-81ab-73c8cbcf59b7" />


<img width="1520" height="896" alt="image" src="https://github.com/user-attachments/assets/2cd72f23-618a-454a-a002-2bf4c5b58689" />

<img width="1512" height="871" alt="image" src="https://github.com/user-attachments/assets/209c95cc-1665-4802-af74-f6601c913adb" />


<img width="1601" height="895" alt="image" src="https://github.com/user-attachments/assets/1554e0a3-54b6-4394-ad75-763aa889ccde" />


<img width="1917" height="848" alt="image" src="https://github.com/user-attachments/assets/9684f6d1-32d0-4ca7-97e7-08ac2ce5a8a7" />


<img width="1905" height="805" alt="image" src="https://github.com/user-attachments/assets/77df0394-89e9-40d3-8780-8a97da3eb22d" />


<img width="1797" height="817" alt="image" src="https://github.com/user-attachments/assets/2ff00230-bef8-4b60-81ef-614c8863d584" />


<img width="1901" height="835" alt="image" src="https://github.com/user-attachments/assets/c9b9793e-570b-4456-b333-360a75b15756" />


https://learn.microsoft.com/en-us/azure/databricks/getting-started/high-level-architecture
The information was grabbed from the above link
    
![](https://learn.microsoft.com/en-us/azure/databricks/_static/images/getting-started/object-hierarchy.png)


A Azure Databricks **account** is the top-level construct that you use to manage Azure Databricks across your organization. At the account level, you manage:

-   Identity and access: Users, groups, service principals, and user provisioning.
-   Workspace management: Create, update, and delete workspaces across multiple regions.
-   Unity Catalog metastore management: Create and attach metastore to workspaces.
-   Usage management: Billing, compliance, and policies.

An account can contain multiple workspaces and Unity Catalog metastores.

-   **Workspaces** are the collaboration environment where users run compute workloads such as ingestion, interactive exploration, scheduled jobs, and ML training.
-   **Unity Catalog metastores** are the central governance system for data assets such as tables and ML models. You organize data in a metastore under a three-level namespace:
<catalog-name>.<schema-name>.<object-name>

Metastores are attached to workspaces. You can link a single metastore to multiple Azure Databricks workspaces in the same region, giving each workspace the same data view.

## Workspace architecture

Azure Databricks operates out of a **control plane** and a **compute plane**.

-   The **control plane** includes the backend services that Azure Databricks manages in your Azure Databricks account. The control plane is located in the Azure Databricks account, not your cloud account. The web application is in the control plane.
-   The **compute plane** is where your data is processed. There are two types of compute planes depending on the compute that you are using.
    
    -   For serverless compute, the serverless compute resources run in a _serverless compute plane_ in your Azure Databricks account.
    -   For classic Azure Databricks compute, the compute resources are in your Azure subscription in what is called the _classic compute plane_. This refers to the network in your Azure subscription and its resources.

Metastores are attached to workspaces. You can link a single metastore to multiple Azure Databricks workspaces in the same region, giving each workspace the same data view.

Classic Azure Databricks workspaces have an associated storage account known as the **workspace storage account**. The workspace storage account is in your Azure subscription.

The following diagram describes the general Azure Databricks architecture for classic workspaces.

Serverless workspace architecture
Workspace storage in serverless workspaces is stored in the workspace's default storage. You can also connect to your cloud storage account to access your data. The following diagram describes the general architecture for serverless workspaces.
![](https://learn.microsoft.com/en-us/azure/databricks/_static/images/getting-started/architecture-azure.png)

Serverless workspace architecture
Workspace storage in serverless workspaces is stored in the workspace's default storage. You can also connect to your cloud storage account to access your data. The following diagram describes the general architecture for serverless workspaces.

<img width="1647" height="855" alt="image" src="https://github.com/user-attachments/assets/963694f6-a69f-4221-9d70-a5f54a21c52d" />


[(refer from microsoft docs)](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/reference-architecture-databricks-on-azure.pdf)

The Azure reference architecture shows the following Azure-specific services for ingesting, storage, serving, and analysis:

-   Azure Synapse and SQL Server as source systems for Lakehouse Federation
-   Azure IoT Hub and Azure Event Hubs for streaming ingest
-   Azure Data Factory for batch ingest
-   Azure Data Lake Storage Gen 2 (ADLS) as the object storage for data and AI assets
-   Azure SQL DB and Azure Cosmos DB as operational databases
-   Azure Purview as the enterprise catalog to which UC exports schema and lineage information
-   Power BI as the BI tool
-   Azure OpenAI can be used by Model Serving as an external LLM

## How it works in Databricks

At a high level:

User / SQL / Notebook  
↓  
Databricks SQL or Spark  
↓  
Unity Catalog  
↓  
Lakehouse Federation Connection  
↓  
External Source  
Snowflake / PostgreSQL / SQL Server / BigQuery / Redshift / etc.

Unity Catalog  -> Central governance layer for data and AI assets

### Lakehouse Federation

Lakehouse Federation lets Databricks connect to external data systems without moving or copying the data into Databricks.

Lakehouse Federation lets Databricks connect to external systems like Snowflake, BigQuery, PostgreSQL, MySQL, Redshift, Azure SQL, Synapse, Salesforce, SAP, AWS Glue, Hive Metastore, and other catalogs, so users can discover, query, and control that data from Databricks through Unity Catalog

After connecting these systems, users can discover, query, and manage that external data directly from Databricks using Unity Catalog.

## What Lakehouse Federation Does

Lakehouse Federation allows Databricks users to:

- Access external data sources from Databricks
- Query data without copying it into Databricks
- Discover tables, schemas, and catalogs from external systems
- Apply governance and access control using Unity Catalog
- Work with data across multiple platforms from one place
- Reduce the need for data duplication and migration

## Why It Is Useful

Without Lakehouse Federation, companies often need to move data from external systems into Databricks before users can analyze it.

With Lakehouse Federation, Databricks can connect to the external system and query the data where it already exists.

This helps teams save time, reduce storage costs, and avoid unnecessary data movement.

## Example

Assume your company has customer data in Snowflake and sales data in PostgreSQL.

Using Lakehouse Federation, Databricks can connect to both systems and allow users to query that data directly from Databricks.

For example:
``` Sql
SELECT 
  c.customer_id,
  c.name,
  t.total_amount,
  b.invoice_status
FROM snowflake_catalog.sales.transactions t
JOIN postgres_catalog.app.customers c
  ON t.customer_id = c.customer_id
JOIN azure_sql_catalog.billing.invoices b
  ON c.customer_id = b.customer_id;
```

## Big picture

In Databricks Lakehouse Federation, there are **two federation patterns**:

1.  **Query Federation** — Databricks queries an external database/warehouse through a connector.
2.  **Catalog Federation** — Databricks/Unity Catalog federates external catalog metadata and reads the underlying table data directly from storage.

# 1\. Query Federation

**Query Federation** means Databricks connects to an external system like **Snowflake, PostgreSQL, MySQL, SQL Server, Redshift, BigQuery, Azure Synapse, or another database**, and sends SQL queries to that system.

Think of it like:

Databricks SQL / Notebook  
        ↓  
Unity Catalog connection  
        ↓  
External database / warehouse  
        ↓  
Result comes back to Databricks

## Simple meaning

Databricks does **not own the data** and usually does **not read the files directly**. Instead, Databricks talks to the external database using a connector/JDBC-style connection.

# 2\. Catalog Federation

**Catalog Federation** means Databricks connects to an external catalog/metastore, brings that metadata into Unity Catalog as a **foreign catalog**, and then Databricks reads the underlying data files directly from object storage.

Think of it like:

Databricks SQL / Spark  
        ↓  
Unity Catalog  
        ↓  
Foreign catalog metadata  
        ↓  
Cloud object storage files  
        ↓  
Databricks compute reads the data

## Simple meaning

Catalog federation is more about **federating metadata** than just querying an external database.


# Very simple analogy

## Query Federation

Like calling another restaurant and asking them to cook the food, then they send you the dish.

Databricks asks Snowflake/PostgreSQL to process data.  
External system does part of the work.  
Databricks receives the result.

## Catalog Federation

Like getting the recipe/menu from another restaurant, but cooking the food in your own kitchen.

Databricks uses external catalog metadata.  
Databricks reads the files directly.  
Databricks compute does the processing.

# When should you use Query Federation?

Use **Query Federation** when:

| Situation | Example |
| --- | --- |
| Data is in an external database | PostgreSQL, MySQL, SQL Server |
| Data is in a warehouse | Snowflake, BigQuery, Redshift |
| You want quick access without ETL | Explore customer data before ingestion |
| You want to join Databricks data with external data | Join Delta features with Snowflake transactions |
| You are building a migration plan | Validate external source before moving to Delta |


# When should you use Catalog Federation?

Use **Catalog Federation** when:

| Situation | Example |
| --- | --- |
| You already have tables registered in Hive Metastore | Legacy Databricks Hive tables |
| Your metadata is in AWS Glue | Glue catalog tables over S3 data |
| You are migrating to Unity Catalog | Incrementally move schemas/tables |
| You want central governance without immediately moving all tables | Hybrid UC + external catalog model |
| Your data is already in cloud object storage | S3, ADLS, GCS |


# Architecture examples

## Query Federation architecture

User  
 ↓  
Databricks SQL Warehouse / Notebook  
 ↓  
Unity Catalog  
 ↓  
Foreign Connection  
 ↓  
External Database  
PostgreSQL / Snowflake / BigQuery / SQL Server  
 ↓  
Result returned to Databricks

Best for:

Operational DB + Warehouse + Databricks ML

Example:

PostgreSQL customers  
\+ Snowflake transactions  
\+ Databricks churn features  
\= ML training dataset


## Catalog Federation architecture

User  
 ↓  
Databricks SQL Warehouse / Notebook  
 ↓  
Unity Catalog  
 ↓  
Foreign Catalog  
 ↓  
External Metastore / Catalog  
Hive Metastore / AWS Glue / Snowflake catalog  
 ↓  
Cloud object storage  
S3 / ADLS / GCS  
 ↓  
Databricks compute processes files

Best for:

Existing data lake migration to Unity Catalog

Example:

AWS Glue tables on S3  
→ exposed in Unity Catalog  
→ governed and queried from Databricks

* * *

# Which one is better?

It depends on where your data and metadata live.

| Requirement | Best choice |
| --- | --- |
| Query PostgreSQL, MySQL, SQL Server | Query Federation |
| Query Snowflake or BigQuery tables | Query Federation |
| Govern old Hive Metastore tables | Catalog Federation |
| Federate AWS Glue metadata | Catalog Federation |
| Migrate gradually to Unity Catalog | Catalog Federation |
| Join operational DB data with Delta tables | Query Federation |
| Build long-term lakehouse governance over object storage | Catalog Federation |
| Avoid external warehouse compute cost | Catalog Federation may be better |
| Need real-time operational data access | Query Federation may be better |


# Interview-ready answer

**Query Federation** allows Databricks to query external databases and warehouses by pushing SQL to the remote source and returning results to Databricks. It is useful for accessing systems like PostgreSQL, Snowflake, BigQuery, Redshift, and SQL Server without copying the data.

**Catalog Federation** allows Unity Catalog to federate metadata from external catalogs or metastores such as Hive Metastore or AWS Glue, so Databricks can govern and query those tables while reading the underlying data directly from cloud object storage using Databricks compute.

In short:

> Query Federation connects to external query engines. Catalog Federation connects to external catalogs and lets Databricks process the underlying data.
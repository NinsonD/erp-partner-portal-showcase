# ERP Partner Portal

**From partner submissions to ERP master data**

A portfolio case study by **Ninson Dobiyas**. I built a PHP and MySQL portal to collect customer and supplier e-invoicing details and integrated it with ERPNext through its REST API. The aim was to reduce manual re-entry and keep a record of what changed.

![Animated walkthrough of a fictional partner submission flowing through validation, matching and an ERP update](portal-to-erp.gif)

## Why it matters

| The work Accounts had to do | What the integration changes |
| --- | --- |
| Collect details across messages, documents and spreadsheets | Partners submit company, registration and tax details through a structured customer or supplier form. |
| Find the right ERP record despite variations in company names | Partner type and an exact Tax Registration Number (TRN) match identify eligible records. |
| Retype tax identifiers and check the result by hand | Selected fields can be updated through REST, with an outcome recorded for follow-up. |
| Resolve duplicate records and inconsistent submissions | Disabled records are excluded. Unmatched submissions and conflicting TINs are flagged for review. |

## How the sync works

```mermaid
flowchart TD
    A["Customer or supplier form"] --> B["PHP validation and MySQL submission"]
    B --> C["Find ERPNext records by type and exact TRN"]
    C --> D{"Eligible match and consistent TIN?"}
    D -->|Yes| E["Update mapped fields through REST"]
    D -->|Needs review| F["Record the exception"]
    E --> G["Record the sync outcome"]
```

The **TRN** is the lookup key. The **TIN** is a separate value carried by the submission. The customer example shows the TIN going into the ERP electronic endpoint field. Supplier attributes depend on the field mapping in the target ERP.

**Stack** · PHP · MySQL · Bootstrap · ERPNext / Frappe REST API

## Demo screenshot

![Illustrative portal dashboard with fictional records and sync outcomes](sync-dashboard.png)

The walkthrough and screenshot use fictional records and illustrative screens. The repository contains the public case study and demo media.

## How the showcase was built

```mermaid
flowchart TD
    A["Lead defines the case study"] --> B["Architecture sub-agent reviews the portal"]
    A --> C["Visuals sub-agent creates the fictional demo"]
    A --> D["Publishing sub-agent checks GitHub access"]
    B --> E["Lead reviews and publishes the showcase"]
    C --> E
    D --> E
```

The sub-agents contributed to the portfolio showcase. The portal-to-ERP data flow is a separate application workflow.

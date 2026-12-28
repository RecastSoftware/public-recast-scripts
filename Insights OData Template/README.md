# Right Click Tools Insights Power BI Template

A Power BI template for reporting on inventory collected by **Right Click Tools Insights**. The template connects to the OData feed in **Recast Management Server (RMS)** and gives you a set of ready-made dashboards you can use as-is or customize for your environment.

The data comes from Right Click Tools Insights through the Recast Agent, so you don't need Intune or ConfigMgr behind it. If you're using either one, the template works the same way.

## Versioning

- **Current version:** 2612.01
- This is the initial release.

## How it works

1. Right Click Tools Insights collects inventory from your devices through the Recast Agent.
2. Recast Management Server stores it.
3. The OData feed exposes it.
4. Power BI (or any reporting tool that can read an OData feed) pulls it in.

## Requirements

- A Right Click Tools Insights license
- Recast Management Server version 5.13.2610 or later
- Recast Agent version 5.13.2610 or later, deployed to your devices
- Power BI Desktop or Power BI Report Server (September 2022 or later)
- Microsoft SQL Server Standard 2025 (recommended) or any supported version of SQL Server Standard

## Getting started

### 1. Install Power BI Desktop

Download and install [Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494). If you're publishing to Power BI Report Server, use the version of Power BI Desktop optimized for Report Server instead.

### 2. Download the template

Download [RightClickToolsInsightsDashboardTemplate_2612.01.pbit](./RightClickToolsInsightsDashboardTemplate_2612.01.pbit).

### 3. Open the template and enter your RMS URL

When you open the template, Power BI asks for a value in the **RMSURL** field. Enter your OData feed URL:

```
https://<RMS_Server_URL>:<Port>/api/internal/endpointinsights/managementserver/insights/odata
```

### 4. Sign in

If prompted, sign in with the same credentials you use for RMS. There's no separate account or API key to set up.

### 5. Load the data

Power BI pulls the Insights inventory from RMS and fills in the dashboards. Depending on how big your environment is, the first load might take a few minutes. Once it's done, you'll land on the **Overview** page. Every page shows when the data was last refreshed.

## Included dashboards

Most pages have summary visuals and filters at the top and a detailed table underneath. Many tables include a **System Info** link that opens the Right Click Tools **System Information** tool for that device, so you can check real-time details on the machine right from the report.

| Page | What it shows |
|---|---|
| **Overview** | Summary cards (total devices, software installs, user-installed apps, device manufacturers, average inventory age), plus Manufacturer Device Count, Operating System Versions, Inventory Compliance (last 7 days), Top Missing Updates, and Application Drift |
| **Application Inventory** | Each application with publisher, version, architecture, installation context, and install count |
| **Application Inventory Detail** | Everything installed on a device, including publisher, version, architecture, and installation context |
| **Windows Update Compliance** | Top missing updates, update installation status, and missing updates by device, searchable by device name or KB article ID |
| **Windows Servicing Compliance** | OS versions and Windows builds, with OS caption, version, build number, logged-on user, architecture, language, last boot time, and install date |
| **Hardware and Firmware Audit** | Devices by manufacturer, model, and chassis type, with BIOS version, OS version, device type, and last user |
| **Device Detail** | A single device's system info, printers, shared folders, docking stations, monitors, disk drives and free space, local administrators, and local users |

## Customizing the template

Once the data is in Power BI, you can:

- Change or remove visuals that don't fit your environment
- Add your own filters, measures, and pages
- Build reports for specific teams like security, service desk, or leadership
- Combine Insights inventory with other data sources you already report on

If you're new to Power BI, start with the **Model** view. Most tables relate back to the **Devices** table, so that's usually the best one to build from.

You're not limited to Power BI. Any reporting tool that can consume an OData feed can use the same data.

## Resources

- [Connect Power BI to Insights (Recast Help Center)](https://docs.recastsoftware.com/help/insights-odata-feed-for-power-bi)
- [Download Power BI Desktop](https://www.microsoft.com/en-us/download/details.aspx?id=58494)
- [Recast Software Ideas / Feature Requests](https://ideas.recastsoftware.com/)
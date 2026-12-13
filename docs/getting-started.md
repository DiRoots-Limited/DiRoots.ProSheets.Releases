---
layout: default
title: Getting Started
description: "Install ProSheets for Autodesk Revit, export your first PDF, compare Free and Premium, and troubleshoot common problems."
nav_order: 2
nav_sections:
  - title: "Download"
    anchor: download
  - title: "System requirements"
    anchor: system-requirements
  - title: "Install"
    anchor: install
  - title: "Your first export"
    anchor: your-first-export
  - title: "Free vs Premium"
    anchor: free-vs-premium
  - title: "Updates"
    anchor: updates
  - title: "Uninstall"
    anchor: uninstall
  - title: "Troubleshooting"
    anchor: troubleshooting
  - title: "Next steps"
    anchor: next-steps
---

# Getting Started
{: .no_toc }

Install ProSheets and export one Revit sheet to PDF. Already installed? [Start your first export](#your-first-export).
{: .fs-6 .fw-300 }

ProSheets 2.6.0 · Updated 13 December 2026 · [IT deployment guide](it-administration.html)
{: .text-small .text-grey-dk-100 }

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Download

[Download ProSheets](https://diroots.com/revit-plugins/revit-to-pdf-dwg-dgn-dwf-nwc-ifc-and-images-with-prosheets/){: .btn .btn-di-orange }

## System requirements

- **Revit 2018–2027** on a [supported version of Windows](https://www.autodesk.com/support/technical/article/caas/sfdcarticles/System-requirements-for-Autodesk-Revit-products.html).
- **Administrator permissions** to install ProSheets for all users on the computer.
- **Internet access** for license validation and free export tracking. See [offline environments](FAQs.html#special-case-offline-environments) for exceptions.

**Do I need PDF24?** The installer includes a compatible version. You do not need to install it separately. If you have ProSheets Premium and Revit 2022 or later, you can use **Revit Native** for PDF export and skip PDF24 during silent installation.
{: .note }

## Install

### Standard installation

1. Run the ProSheets installer.
2. Select the Revit versions you use and click **Install**.

   ![Select Revit versions in the ProSheets installer](../assets/images/PS-Install.gif)

3. When installation finishes, click **Finish**.

   ![Completed installation with the Finish button](../assets/images/PS-Complete.png)

4. Restart your computer. Open a Revit project and look for ProSheets on the **ProSheets** or **DiRootsOne** ribbon tab. To change its location, see [Ribbon tab placement](ui-components/settings.html#ribbon-tab-placement).

[Export your first PDF →](#your-first-export)

### Silent installation

For deployment to multiple computers, replace `<installer-name>` with the installer name. See [IT administration](it-administration.html) for installation paths, network access and update settings.

- Install for all compatible Revit versions.

  ```cmd
  <installer-name>.exe /i // /qn accept_eula=1
  ```

- Disable automatic update checks. Users will no longer receive update prompts.

  ```cmd
  <installer-name>.exe /i // /qn accept_eula=1 UPDATER="FALSE"
  ```

- Exclude specific Revit versions. All available Revit versions are selected by default; set the property of each version to skip to an empty value.

  ```cmd
  <installer-name>.exe /i // /qn accept_eula=1 checkbox2018="" checkbox2019=""
  ```

- Skip PDF24 installation. You can export PDFs without PDF24 by using the native Revit PDF exporter in Revit 2022 or newer with a [ProSheets Premium license](https://diroots.com/revit-plugins/quote-request/).
  {: .warning }

  ```cmd
  <installer-name>.exe /i // /qn accept_eula=1 INSTALL_PDF24=""
  ```

## Your first export

Open a project with at least one sheet. For this test, use a sheet from the main model and an empty local folder.

1. **[Selection](ui-components/selection-tab.html)** — Select the checkbox beside one sheet. Note its sheet number and click **Next**.
2. **[Formats](ui-components/formats-tab.html#pdf-settings)** — Select only **PDF**. In the PDF settings, choose **PDF24** or, if eligible, **Revit Native**. Select **Create separate files** and click **Next**.
3. **[Create](ui-components/Create-tab.html#export-location)** — Select **Local**, open the **Local** tab and browse to your folder using **…**. Check the file name, paper size and orientation in the queue, then click **Create**.

When you see **Export completed**, click **Open Folder**. Open the PDF and check the sheet number, orientation and title block. If the sheet is cropped, review [paper size and orientation](ui-components/Create-tab.html#paper-size-and-orientation).

<details>
<summary>Watch the steps in ProSheets</summary>
<p>Choose sheets or views</p>
<img loading="lazy" src="../assets/images/GIFs/Selection/PS-RadioButton.gif" alt="Switch between Revit sheets and views in Selection">
<p>Select the export format</p>
<img loading="lazy" src="../assets/images/GIFs/FileFormats/PS-SelectFormat.gif" alt="Choose output formats on the Formats tab">
<p>Review the export results and retry any failures</p>
<img loading="lazy" src="../assets/images/GIFs/Export/PS-Export-Retry.gif" alt="Check export results and retry failed items">
</details>

## Free vs Premium

| Feature | Free | Premium |
|:---|:---|:---|
| Monthly exports per user, across all formats | 150 | Unlimited |
| PDF24 | Yes | Yes |
| Native PDF export in Revit 2022 or later | No | Yes |
| Combine PDFs by group | No | Yes |
| Export from linked models | No | Yes |
| Schedule exports | No | Yes |

[Compare plans and request a quote](https://diroots.com/revit-plugins/revit-to-pdf-dwg-dgn-dwf-nwc-ifc-and-images-with-prosheets/)

## Updates

When you close Revit, ProSheets checks for updates if a check is due. If an update is available, choose to install it now or ask for a reminder tomorrow.

![ProSheets update prompt](../assets/images/updater-default.png)

### Updater settings

By default, ProSheets checks every two days. You can change the frequency and download folder. To check once a year, set the interval to **365 days**. To disable checks during deployment, use the [silent installation option](#silent-installation).

For machine-wide settings, see [IT administration](it-administration.html#manage-updates).

Please update ProSheets before contacting support. Support is only available for the latest version.
{: .important }

## Uninstall

### Using the installer
{: #using-the-installer-user-interface }

1. Run the ProSheets installer.
2. Click **Remove**.

   ![Remove ProSheets using the installer](../assets/images/PS-Remove.gif)

3. When removal finishes, click **Finish**.

PDF24 remains installed. Remove it separately if you no longer need it.
{: .note }

### Using the installer silently

```cmd
<installer-name>.exe /x // /qn
```

### Using Windows Control Panel
{: #from-the-control-panel }

Open **Control Panel → Programs → Programs and Features**. Right-click **ProSheets**, select **Uninstall** or **Uninstall/Change** and follow the prompts.

## Troubleshooting

| Symptom | What to check |
|:---|:---|
| ProSheets is missing from the ribbon | Confirm that you selected this Revit version during installation. Check [ribbon placement](ui-components/settings.html#ribbon-tab-placement) and restart Revit. |
| No PDF appears in the folder | Check **Progress** in the queue, then review the [PDF24 printer settings](FAQs.html#why-i-cant-see-the-pdfs-being-created-in-the-output-location). |
| One or more rows failed | Read the note beside each failed row, correct the issue and [retry the export](ui-components/Create-tab.html#export-results-and-retry). |
| ProSheets reports no internet connection | Check [network access and licensing](FAQs.html#why-does-prosheets-show-no-internet-connection). |

## Next steps

- [Build file names from Revit parameters](ui-components/selection-tab.html#custom-file-name) and [save your settings in a profile](ui-components/Profiles.html).
- [Prepare a drawing package or schedule a weekly export](workflows.html).
- [Connect an AI app](ui-components/connect-ai-apps.html) in Revit 2025 or later.
- [Watch video tutorials](english-tutorials.html) or [browse the FAQs](FAQs.html).

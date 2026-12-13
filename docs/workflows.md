---
layout: default
title: Export workflows
nav_order: 4
---

# Export workflows

## Issue a PDF and DWG package

1. In **Selection**, choose the View/Sheet Set for this issue. Use [Custom File Name](ui-components/selection-tab.html#custom-file-name) to combine sheet number, sheet name and revision. Check the preview for duplicate names.
2. In **Formats**, select **PDF** and **DWG**. Choose **Create separate files** for PDF and review the [DWG settings](ui-components/formats-tab.html#dwg-settings).
3. In **Create**, select **Local** and choose a new issue folder. Confirm both formats appear in the queue, then click **Create**.
4. Review [warnings and failed rows](ui-components/Create-tab.html#export-results-and-retry). Open the folder and check a matching PDF and DWG before distributing the package.

## Create one PDF per discipline

With Premium, you can turn a single selection into separate architectural, structural and services PDFs.

1. Select the sheets and confirm each has a value for the parameter your team uses for discipline.
2. In **Formats → PDF**, select **Combine views/sheets into multiple files**. Set **Group by** to that parameter.
3. Check the group count. Use **Custom File Name** to include the group and **Order sheets and views** to sort by sheet number. Click **OK**.
4. Review the [combined PDF settings](ui-components/formats-tab.html#combine-sheets-and-views-into-pdf-files), then export from **Create**. Verify the page order in each PDF.

## Schedule a weekly issue

1. Save the model and run a test export. [Save a profile](ui-components/Profiles.html) for reuse.
2. With Premium, turn on **Schedule Publish** in **Create**. Select the first date and time, click **Apply**, choose **Weekly** and select the issue day.
3. Check the [Scheduling Assistant requirements](ui-components/Create-tab.html#scheduling-assistant), including worksets and the installed Revit version. After the first run, verify the files in the destination folder.

## Known limitations

- Revit Server models cannot be scheduled.
- Linked sheets and views cannot be saved in a View/Sheet Set. Combining sheets into one PDF produces a separate combined file for each linked model.
- Native PDF export requires Premium and Revit 2022 or later. Grouping by Sheet Collection requires Revit 2025 or later.

**Save the main model first.** Some [linked model exports](ui-components/selection-tab.html#export-from-linked-models) close the main model and discard unsaved changes.
{: .warning }

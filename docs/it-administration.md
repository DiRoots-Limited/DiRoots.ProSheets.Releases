---
layout: default
title: IT administration
nav_order: 5
---

# IT administration

## Deploy ProSheets

1. Check [Revit and Windows compatibility](getting-started.html#system-requirements). Run the installer with administrator permissions. It installs ProSheets for all users.
2. Choose the [silent installation command](getting-started.html#silent-installation). All compatible Revit versions are selected by default. Keep PDF24 for users who need PDF export unless they have both Premium and Revit 2022 or later.
3. Restart the computer and test [one PDF export](getting-started.html#your-first-export) with a standard user account on each target Revit version.

| Revit version | Add-in location |
|:---|:---|
| 2018–2026 | `%ProgramData%\Autodesk\Revit\Addins\<Revit version>\` |
| 2027 and later | `%ProgramFiles%\Autodesk\Revit\Addins\<Revit version>\` |

## Manage updates

To change the interval for all users, edit `%ProgramData%\ProSheets\Settings\updater.ini`. Change `CheckFrequency=2` to `CheckFrequency=365` for an annual check. To disable automatic checks during installation, use [UPDATER="FALSE"](getting-started.html#silent-installation).

## Network, printing and AI access

- Review [network requirements, log locations and offline licensing](FAQs.html#why-does-prosheets-show-no-internet-connection).
- If PDF export fails for standard users, check [printer permissions](FAQs.html#printer-permission-issue-in-prosheets-failed-to-access-print-parameters).
- Before enabling AI apps, review [project data access](ui-components/connect-ai-apps.html#your-data) and the [machine policy](ui-components/connect-ai-apps.html#for-it-administrators).

## Remove ProSheets

Use the [silent uninstall command](getting-started.html#using-the-installer-silently). PDF24 remains installed. Check whether other applications use it before removing it separately.

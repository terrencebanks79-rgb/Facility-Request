# South High Facility Requests flow

This package contains the exported Power Automate flow **South High Facility Requests - Site Owned Clean** and an analysis of its behavior. Version 2 is in `import-this/`; its extracted files are in `source/` for inspection and version comparison. The original ZIP is in `original-export/` for rollback. Follow `SETUP.md` to install version 2: it needs new SharePoint columns, a shared calendar, an Office 365 Outlook connection, and a few form questions picked in the designer.

The export is a Power Automate flow package, not a Power Platform solution. To move it, use the Power Automate package import process and select the recipient's connections. The form, SharePoint site and list, list columns, and approver must exist and be configured for the destination. Import and live behavior have not been tested here.

Read `FLOW-ANALYSIS.md` before using or sharing it. The export contains internal identifiers, a SharePoint address, and an email address. Use a private repository with authorized access; do not publish it publicly without a separate review and sanitization. Redacting a copy may make it unsuitable for import.

To add this folder to GitHub, create a private repository and upload this folder's contents, or initialize Git locally and push to a private remote. Do not upload unrelated spreadsheets or records from the surrounding workspace. Review your organization's sharing rules first.

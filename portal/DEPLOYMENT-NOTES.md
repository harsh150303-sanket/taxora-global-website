# Portal deployment notes

The static frontend is served from the existing Netlify site under `/portal/`.

## Frontend routes
- `/portal/` — client workspace preview
- `/portal/admin.html` — admin client-management preview

## Planned storage integration
Use the Taxora SharePoint site and its document library as the document store, subject to confirming the Microsoft 365 tenant/license and Microsoft Graph permissions. A secure backend should call Microsoft Graph to create each client's folder tree from the standard template and apply client-specific access. Do not expose privileged Graph tokens or app secrets in browser JavaScript.

## Production requirements
Implement Microsoft Entra ID authentication, secure server-side sessions, invitation-only onboarding, role checks and client-to-folder authorization. Use authenticated specific-person sharing; do not use anonymous links. Add audit logging, upload validation, malware scanning, retention/versioning and tested backup/recovery. Verify that one client cannot discover or access another client's files.

The current UI is a visual prototype only. No real login, client persistence, Microsoft Graph connection, SharePoint provisioning, invitations or file upload is active. Do not upload real client tax, identity, payroll or banking documents until the complete production workflow has been security-tested.

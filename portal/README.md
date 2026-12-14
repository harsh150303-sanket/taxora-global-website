# Taxora Portal — frontend prototype

This folder contains the client workspace and admin client-management UI previews.

## Preview URLs
- Client workspace: `/portal/`
- Admin workspace: `/portal/admin.html`

## Current status
Both pages are frontend-only prototypes. The client sign-in accepts any non-empty email/password pair and does not authenticate anyone. The admin form adds sample client records only to browser memory. Folder templates are displayed as a preview; no Microsoft 365 users, invitations, SharePoint folders, permissions or documents are created or persisted.

## Planned Microsoft 365 architecture
- SharePoint document library for Taxora client documents.
- A separate folder/workspace for each client, created from a standard folder template.
- Microsoft Graph integration through a secure server-side API.
- Invitation-only client accounts and server-enforced client-to-folder authorization.
- SharePoint/OneDrive external sharing configured for specific authenticated people only.

## Production work still required
- Confirm tenant licensing and supported Microsoft Graph delegated/application permissions for the actual Microsoft 365 account.
- Register an application in Microsoft Entra ID and implement secure OAuth sign-in and token handling.
- Backend API, database and server-side role/tenant authorization.
- Admin-created client records, invitation workflow, folder provisioning and least-privilege permission assignment.
- Upload/download flow, file type and size validation, malware scanning/quarantine, audit logs, retention, versioning and backups.
- Test cross-client isolation and account offboarding before using real client data.

Never place Microsoft client secrets, refresh tokens or privileged credentials in browser code. This prototype must not be used for real tax, identity, payroll or banking documents.

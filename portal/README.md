# Taxora Portal — UI preview

This folder contains the first visual prototype for the Taxora web client workspace.

## Preview
Open `/portal/` on the deployed Netlify site. The sign-in screen is a **non-authenticated preview only**. Any non-empty email/password pair opens a sample workspace. Folder creation and file selection only modify in-memory browser state; no file is uploaded or persisted.

## Production work still required
- Backend API and PostgreSQL migrations
- Secure invitation-only account provisioning and expiring single-use invitation tokens
- Password hashing, MFA, session rotation, rate limiting and recovery flows
- Role/tenant authorization enforced server-side (super-admin, admin, employee, client)
- Private AWS S3 bucket, encryption, block-public-access, scoped IAM, short-lived presigned upload/download URLs
- Malware scanning/quarantine, file type/size validation, audit events, versioning, retention and backups
- Email delivery provider for invitations and notifications
- Deployment of API and database, secrets management, monitoring and recovery testing

Never place AWS credentials or privileged tokens in browser code. This prototype must not be used for real tax, identity, payroll or banking documents until the production controls above are implemented and tested.

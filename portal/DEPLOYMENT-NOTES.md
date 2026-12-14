# Portal deployment notes

The portal UI is served as static files by the existing Netlify site under `/portal/`. The current preview does not authenticate users and must not be exposed as a production login.

For production, deploy a separate API service and managed PostgreSQL database. Configure the API origin using server-side environment variables. Configure AWS S3 with a private bucket and block all public access. Use short-lived presigned URLs issued only after the API verifies the authenticated user's role and client assignment. Do not configure public S3 website hosting for client files.

Before go-live, provide AWS account access through a least-privilege IAM role, select an email delivery provider, choose the API/database hosting environment, configure secrets, domain routing and TLS, and complete authorization, upload, malware scanning, backup and restore tests.

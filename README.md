# Praja YT Stream website
Static HTML/CSS; no build dependencies.

## Before publishing
- Replace SUPPORT_EMAIL_TO_CONFIGURE in support.html with your real monitored support email.
- Review privacy.html, google-data.html and terms.html against actual app/backend behavior, especially token storage, retention, deletion, sharing and Limited Use commitments. Add exact retention periods and operator contact details. These are draft policies, not an audit.
- The APK download button links to https://github.com/prajasmp/PrajaYtStream/releases. Ensure the repository and release are public and an APK is attached.

## Deploy
1. Upload contents of this folder to a GitHub repository root.
2. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git. Select repository. Framework preset None; build command empty; output directory `.` (repository root). Deploy.
3. In Pages project > Custom domains, add stream.laksly.online (suggested, not yet configured). Follow DNS prompts. Do not modify bridge.laksly.online.
4. Verify all public pages load over HTTPS.
5. Google Auth Platform > Branding: homepage https://stream.laksly.online/ ; privacy https://stream.laksly.online/privacy.html ; terms https://stream.laksly.online/terms.html ; authorized domain laksly.online. Verify domain ownership if requested.
6. Audience > Publish App; complete OAuth verification, including requested scope justification and demonstration video. Publishing does not itself guarantee verification.

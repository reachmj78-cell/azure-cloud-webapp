# Azure Cloud Hub demo

Static HTML/CSS/JavaScript site. No build or API required.

## GitHub deployment
1. Create a GitHub repository and upload `index.html` and `staticwebapp.config.json` to the repository root.
2. In Azure portal, create **Static Web App**, select GitHub, repository and branch.
3. Build preset: **Custom**. App location: `/`. API location: blank. Output location: blank.
4. Create the resource and allow GitHub Actions to complete. Open the generated URL.

## Direct CLI deployment to an existing Static Web App
1. Install Node.js and run `npm install -g @azure/static-web-apps-cli`.
2. Azure portal > Static Web App > Overview > Manage deployment token. Keep it secret.
3. Extract this ZIP, open a terminal in the extracted folder and run `swa deploy . --deployment-token YOUR_TOKEN --env production`.

The contact form opens the user's mail app; replace with a real API for production contact submissions.

# Dynatrace SaaS (Gen3) — Monaco v2 GitOps Starter

Ready-to-deploy Dynatrace Configuration as Code (Monaco v2) repository for latest Dynatrace SaaS (`.apps.dynatrace.com`) using GitHub Actions and Platform Tokens.

## 1. Dynatrace Platform Token Scopes
In Dynatrace, open **Platform tokens** (or **Access tokens -> Platform tokens**) and generate a token (`dt0s16...`) with these scopes:
- `app-engine:apps:run` (required for Dynatrace Platform metadata)
- `settings:schemas:read`
- `settings:objects:read`
- `settings:objects:write`
- Optional (for SLOs): `slo:slos:read`, `slo:slos:write`

## 2. GitHub Repository Secrets
In your GitHub repo, go to **Settings -> Secrets and variables -> Actions -> New repository secret** and add:
1. `DT_ENV_URL` = `https://<your-env-id>.apps.dynatrace.com` (no trailing `/`)
2. `DT_PLATFORM_TOKEN` = `dt0s16...` (your Platform Token)

## 3. Push to GitHub (PowerShell / VS Code Terminal)
Extract this folder, open it in VS Code, and run:

```powershell
git init
git add .
git commit -m "Initial Dynatrace Monaco SaaS GitOps setup"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/<YOUR_REPO>.git
git push -u origin main
```

## 4. Verify in Dynatrace UI
1. Open the **Actions** tab in GitHub and wait for **Dynatrace Monaco SaaS GitOps** to turn green.
2. In Dynatrace UI, go to **Settings -> Tags -> Automatically applied tags** — you will see `monaco_managed`.
3. To enable the sample Gen3 SLO, add `slo:slos:read` and `slo:slos:write` to your Platform Token, change `skip: true` to `skip: false` in `projects/app-onboarding/slo/config.yaml`, and push your change.

# Deploy the TSD Generator

Run these in **Azure Cloud Shell (Bash)**. Each push to `main` builds a new release on GitHub first (about 2 minutes, see the **Actions** tab). The script waits for it.

## First time (or a fresh Cloud Shell)

```bash
cd ~ && (git clone https://github.com/TTNS-Deployments/TSD-generator.git 2>/dev/null || true) && cd ~/TSD-generator && git pull && bash Deployment/scripts/deploy.sh -e demo
```

## Every update after that

```bash
cd ~/TSD-generator && git pull && bash Deployment/scripts/deploy.sh -e demo
```

## Notes

- **Gemini API key:** the script asks for it if it isn't set on the app yet (input hidden). It's needed for D1 only; press Enter to skip, and D2 still works.
- **When it has worked:** the script ends with `The TSD Generator is live at: https://tsdgen-demo-3lot4e-web.azurewebsites.net`. The first start takes 2–4 minutes.
- **If it doesn't answer:** in the Azure portal open `tsdgen-demo-3lot4e-web` → **Monitoring → Log stream**, restart the app, and look for the `Boot:` line and `Tomcat started on port 80`.
- Settings (resource group, plan, names) are in `Deployment/environments/demo.env`. The full explanation is in `README.md` → **Deploy (Azure Cloud Shell)**.

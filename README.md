# SwitchAppGo — documentation

Personal notes, specifications, and project documentation for **SwitchAppGo**.

This folder sits next to the application repositories under the same parent directory. Use it for architecture notes, runbooks, decisions, onboarding, and other project documentation.

## Related repositories

| Repository | Remote | Summary |
|------------|--------|---------|
| **SwitchAppApis_Teams** | `git@github.com:switchappgo/SwitchAppApis_Teams.git` | Backend APIs for SwitchApp: a multi-project solution (Data, DomainModels, GatewayApis, Services, SharedLibraries, Web) covering loan apps, merchant APIs, identity, gateways, and migrations. Local dev uses Docker, SQL Server, Ngrok, and `DevSetup` scripts for hosts and settings; cache servers and Docker Compose profiles define the startup order. |
| **switchapp-frontend-react** | `git@github.com:switchappgo/switchapp-frontend-react.git` | React frontend for accessing the SwitchApp API and related services (e.g. local dev at [http://localhost:3000](http://localhost:3000) per backend docs). |
| **switchapp-checkout** | `git@github.com:switchappgo/switchapp-checkout.git` | Checkout UI for payment and top-up completion; intended to be loaded by **switchapp-inline** inside an iframe after a transaction has been initialized (e.g. local dev at [http://localhost:3001](http://localhost:3001) per backend docs). |

Clone each repo into the same parent directory as this `docs` folder, for example:

```bash
git clone git@github.com:switchappgo/SwitchAppApis_Teams.git
git clone git@github.com:switchappgo/switchapp-frontend-react.git
git clone git@github.com:switchappgo/switchapp-checkout.git
```

## Contents

Add documents here as you work (architecture, runbooks, decisions, onboarding, and so on).

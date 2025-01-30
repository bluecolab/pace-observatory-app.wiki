# Deploying Backend
Deployment is handled by [GitHub Actions](https://docs.github.com/en/actions).

## Requirements
- shinyapps.io Account
- Keys
   - [token](https://docs.posit.co/shinyapps.io/guide/getting_started/#configure-rsconnect-python) named `RSCONNECT_TOKEN`
   - [secret](https://docs.posit.co/shinyapps.io/guide/getting_started/#configure-rsconnect-python) named `RSCONNECT_SECRET`.  To add tokens and secrets see [here](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-a-repository).
   - To access or create tokens and secrets, see here: https://www.shinyapps.io/admin/#/tokens. 

## Deploying to Dev (https://aquawatchmobile.shinyapps.io/aquawatchmobiledev/)
1. Test locally.
2. Open a PR that has backend changes. Must be in backend_py directory.
3. If all checks are successful, you will see the updated backend here: https://aquawatchmobile.shinyapps.io/aquawatchmobiledev/

To edit the workflow and it's triggers edit: [.github/workflows/dev_backend_delploy.yml](../blob/main/.github/workflows/dev_backend_delploy.yml)

## Deploying to Production (https://aquawatchmobile.shinyapps.io/aquawatchmobilepy/)
1. To deploy to dev follow the above dev deploy checks.
2. Verify dev website works as intended.
3. Approve and merge PR containing the updates.

To edit the workflow and it's triggers edit: [.github/workflows/backend_delploy.yml](../blob/main/.github/workflows/backend_delploy.yml)

## Manual Deployment

One time steps:
1. In a command line enter: `pip install rsconnect-python` to install rsconnect python which will upload the shiny code into the online server. 
2. Log in to shinyapps.io with Blue CoLab credentials (contact Kenji or Leanne or Cronin). 
3. Navigate to Account > Tokens > Show (on a token)  > With Python > Copy to Clipboard > Copy what it tells you to copy
4. Paste the copied text into a command line and run. It should like something like this: `rsconnect add --account aquawatchmobile --name aquawatchmobile --token token --secret secret`.

> [!IMPORTANT]
> If you get a command not found error, you may not have added Python to your path. 

Deploying:
1. Run: `rsconnect deploy shiny /path/to/app --name aquawatchmobile  --title aquawatchmobilepy --app-id 11739222`
2. For the above, put the path to where backend_py is located on your computer.

More here: https://docs.posit.co/shinyapps.io/guide/getting_started/index.html

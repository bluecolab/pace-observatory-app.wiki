# Deploying Backend
Deployment is handled by [GitHub Actions](https://docs.github.com/en/actions).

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
---
name: artifact-promotion
description: Deploy and promote Docker images from repo_a through development and production using repo_deploy.
---

# Artifact Promotion

## Objective

Deploy existing Docker images produced by repo_a without rebuilding them.

## Repositories

- Source repository: ed0803/repo_a
- Deployment repository: ed0803/repo_deploy
- Registry: ghcr.io/ed0803/repo_a

## Rules

- Only deploy images from the approved registry.
- Use an immutable SHA256 image digest.
- Never rebuild the Docker image during promotion.
- Never expose deployment secrets.
- Never deploy to production without explicit approval.

## Development deployment procedure

1. Identify the requested successful main-branch CI run in repo_a.
2. Retrieve the published Docker image digest.
3. Confirm the image reference with the user.
4. Trigger deploy.yml in repo_deploy with target=dev.
5. Monitor the GitHub Actions workflow.
6. Verify that the Render deployment completed.
7. Check the /health and /version endpoints.
8. Report the deployed image reference.

## Production promotion procedure

1. Identify the exact image successfully tested in DEV.
2. Obtain explicit production approval.
3. Trigger deploy.yml with target=prod.
4. Use the same image digest without rebuilding.
5. Verify the production deployment.
6. Report the deployment result.

## Rollback procedure

Deploy a previously approved working image digest after
obtaining authorisation.

## Automation requirements

Use GitHub Actions for repeatable execution.
Use GitHub CLI where appropriate.
Do not bypass failed tests or approval requirements.

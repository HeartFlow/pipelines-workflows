# Gruntwork Pipelines Workflows

These two workflows contain the encapsulated logic for the Gruntwork Pipelines CI/CD system.

They are designed to integrate with the [Gruntwork Pipelines CLI](https://github.com/gruntwork-io/pipelines-cli).

## Workflows

### [pipelines-root.yml](./.github/workflows/pipelines-root.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by the DevOps Foundations `infrastructure-live-root` repository.

Callers using the native [Infracost after hook](https://docs.gruntwork.io/2.0/docs/pipelines/guides/hooks/gruntwork-provided/infracost/)
can optionally pass the GitHub Actions secret `INFRACOST_API_KEY`:

```yaml
jobs:
  pipelines:
    uses: HeartFlow/pipelines-workflows/.github/workflows/pipelines-root.yml@<commit-sha>
    secrets:
      INFRACOST_API_KEY: ${{ secrets.INFRACOST_API_KEY }}
```

Add this mapping alongside the caller's existing secrets. The key is exposed only
to the `Pipelines After Hooks` action, not other steps or jobs. Omitting it leaves
the variable empty and does not enable any hook. Configure the repository's native
after hook separately to run `pipelines hook infracost@v0.7.10`; it requires
Gruntwork Enterprise entitlement.

In the status-check job, Mise setup and after-hook execution use
`MISE_PYTHON_UV_VENV_AUTO=source`: existing uv virtualenvs can be activated, but
Mise does not automatically create one whose symlinks could break Pipelines'
isolated hook workspace copy. Plan/apply tooling is unchanged.

### [pipelines-delegated.yml](./.github/workflows/pipelines-delegated.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by all the other repositories vended as part of DevOps Foundations.

## Customization

Ask Gruntwork Support for guidance on this if you have a subscription.

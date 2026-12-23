# Salesforce CI/CD GitHub Action

This repository contains a GitHub Action to automate the CI/CD process for Salesforce projects. The action is triggered on `workflow_call` and performs a series of steps to test and validate the changes using a Salesforce scratch org. It also creates front-door link and comments the link on the PR that triggered this GitHub action.

## ecr-public-login

Logs Docker in to ECR Public with `ecr-public-pull-role`, which can only log in.

```yaml
permissions:
    contents: read
    id-token: write
steps:
    - uses: TractorZoom/github-actions-shared/ecr-public-login@<commit sha>
    - run: docker pull public.ecr.aws/docker/library/mysql:8.4.8
```

`id-token: write` also lets every step in the job assume any role that trusts the repo. If the job runs
third-party code, first block those runs from `github-cli-role` in `iam-policies` (`NO_DEPLOY_SUBJECTS`).

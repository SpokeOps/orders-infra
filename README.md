# orders-infra

The infrastructure for orders, as a SpokeOps design file in `infra/`.

- Every pull request is planned by SpokeOps: the plan comes back as a comment with what changes, what the checks
  found and the monthly cost estimate (`.github/workflows/spokeops-plan.yml`).
- A merge to `main` applies it in Dev (`.github/workflows/spokeops-apply.yml`).

The workflows sign in with GitHub's OIDC token. No secret is stored.

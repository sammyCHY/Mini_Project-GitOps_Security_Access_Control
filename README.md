# Argo CD Security and Access Control Lab

A learning project focused on Argo CD authentication and role-based access control (RBAC).

## Repository contents

- `argocd-rbac.yaml` — example RBAC configuration.
- `argocd-oauth.yaml` — example OAuth configuration.
- `image/` — screenshots documenting the lab.

## Security review required

The current RBAC example binds the `cluster-admin` ClusterRole to the Argo CD server service account within the `argocd` namespace. This is intentionally called out for review: replace broad access with least-privilege roles before using the configuration beyond a disposable lab.

OAuth settings are environment-specific. Use placeholders in committed examples and store client secrets in a managed secret store; never commit live credentials.

## Lab context

Use an isolated test cluster, review the target namespace and permissions, then verify the effective access. Do not treat this example as a production-ready security configuration.

This repository demonstrates security concepts through coursework; it does not claim a security audit or production outcome.

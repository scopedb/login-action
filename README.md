# login-action

> [!WARNING]
> **This repository is deprecated and archived.** Use [`scopedb/scopedb-actions`](https://github.com/scopedb/scopedb-actions) instead, which installs the `scope` CLI and authenticates to ScopeDB Cloud via GitHub OIDC in a single step.

## Replacement

Replace `scopedb/login-action@v1` (and any separate `scope` CLI install step) with `scopedb/scopedb-actions@v1`:

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  plan:
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - uses: actions/checkout@v7
      - uses: scopedb/scopedb-actions@v1
        with:
          workspace-id: "0123456789ab"
      - run: scope catalog plan --file catalog.yaml --format json > plan.json
```

Existing `workspace-id`, `audience`, job `environment`, `id-token: write` permission, and ScopeDB Console OIDC trust policies continue to work unchanged.

---

## Legacy documentation

GitHub Action for authenticating to ScopeDB Cloud with OpenID Connect. It requests the job's OIDC token from GitHub and exports `SCOPEDB_OIDC_TOKEN` and `SCOPEDB_WORKSPACE_ID`, so [ScopeDB CLI](https://github.com/scopedb/scopedb-cli) data commands (`scope query`, `scope catalog`, `scope doctor`) authenticate without a stored login.

### Usage

```yaml
permissions:
  contents: read
  id-token: write

jobs:
  plan:
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - uses: scopedb/login-action@v1
        with:
          workspace-id: "0123456789ab"
      - run: scope catalog plan --file catalog.yaml --format json > plan.json
```

The job's `environment` shapes the token's `sub` claim. The OpenID Connect trust policy in the Console must match the subject the job actually gets.

### Inputs

| Input          | Required | Default                         | Description                                                  |
| -------------- | -------- | ------------------------------- | ------------------------------------------------------------ |
| `workspace-id` | yes      |                                 | ScopeDB workspace ID that data commands authenticate against |
| `audience`     | no       | `https://control.scopedb.cloud` | OIDC token audience: the control-plane origin                |

### Requirements

- The job or workflow must grant `permissions: id-token: write`; without it GitHub exposes no token endpoint and the step fails.
- A workspace owner must create an OpenID Connect trust policy in the ScopeDB Console whose subject matches the token's `sub` claim. Jobs whose subject matches no policy are rejected.

### Notes

- The token is masked before it is exported and is never written to disk by the action or the CLI.
- Each `scope` invocation exchanges the token for a short-lived workspace credential; nothing is persisted between steps.
- Outside GitHub Actions, export `SCOPEDB_OIDC_TOKEN` and `SCOPEDB_WORKSPACE_ID` directly; this action only bridges GitHub's token endpoint.

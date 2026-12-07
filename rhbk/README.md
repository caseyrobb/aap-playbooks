# rhbk — configure RHBK as the OCP homelab IdP

One-time realm configuration for the Red Hat build of Keycloak instance
deployed by `caseyrobb/cluster-gitops`
(`charts/platform/redhat-build-of-keycloak`,
https://sso.apps.ocp.redcomet.ca, namespace `redhat-build-of-keycloak`).

Creates (idempotently): realm `ocp`, group `ocp-cluster-admins`, user
`crobb`, the `openshift` OAuth client for the OCP OAuth server, and the
**GitHub social identity provider**. Realm content is not GitOps'd because
the GitHub client secret cannot live in Git — everything else (operator,
instance, Route, DB, OCP OAuth CR) is in `cluster-gitops`.

## Prerequisites

1. Keycloak CR `Ready` in ArgoCD (`rhbk-0` Running/Ready).
2. A GitHub **OAuth App** (https://github.com/settings/developers):
   * Homepage: `https://sso.apps.ocp.redcomet.ca`
   * **Authorization callback URL:**
     `https://sso.apps.ocp.redcomet.ca/realms/ocp/broker/github/endpoint`
3. Secrets in Vault (KV v2, mount `chaos`) — same generator convention as
   the rest of the fleet:

   ```sh
   vault kv put chaos/ocp/rhbk-admin username=admin password=$(openssl rand -base64 24)
   vault kv put chaos/ocp/rhbk-db username=keycloak password=$(openssl rand -base64 24)
   vault kv put chaos/ocp/rhbk-openshift-client client-secret=$(openssl rand -base64 32)
   vault kv put chaos/ocp/rhbk-github client_id=<GITHUB_CLIENT_ID> client_secret=<GITHUB_CLIENT_SECRET>
   ```

   `rhbk-admin` and `rhbk-db` must exist BEFORE ArgoCD syncs the RHBK chart
   (their ExternalSecrets block the instance otherwise).

## Run

```sh
VAULT_TOKEN=<token with read on chaos/data/ocp> \
  ansible-playbook -i localhost, rhbk/rhbk.yml
```

On AAP: import this repo, build the execution environment from `rhbk/ee`
(community.general + community.hashi_vault on
`ee-minimal-rhel9`), and inject `VAULT_TOKEN` as a machine credential.

## After it succeeds

OCP already federates to RHBK via the `rhbk` provider in the OAuth CR
(`cluster-gitops` `values/clusters/ocp/openshift-oauth.yaml`). Log out of the
console → *Log in with GitHub* → you land as `crobb`, group
`ocp-cluster-admins` → `cluster-admin`. Once burn-in is clean, delete the
`keycloak` provider entry from that overlay (and later the chaos Keycloak).

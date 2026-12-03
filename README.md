# RHACS policy GitOps

This repository uses an Argo CD app-of-apps layout:

- `bootstrap/root-application.yaml` installs the root Application.
- `applications/` declares a child Application for each policy example.
- Each `apps/<example>/` directory contains that example's RHACS custom policy and its default-policy disable hook.

To add another example, create a new `apps/<example>/` directory with its replacement policy and a copy of `apps/exec-into-pod-policy/disable-system-policy-job.yaml`, then include the copied Job in that app's `kustomization.yaml`. Set `POLICY_NAME` to the exact built-in policy name and give the Job a unique `metadata.name`. The hook verifies there is exactly one exact-name match and that RHACS marks it as a system/default policy before disabling it. Then add an Argo CD Application manifest under `applications/` and include that manifest in `applications/kustomization.yaml`. This keeps each example's disable target with that example instead of changing a shared disable app.

## Bootstrap

Both Application manifests are configured to use `git@github.com:jcawte-rh/rhacs-policy-as-code.git` and the `main` branch. Commit and push the manifests to `main` before applying the root Application. Configure OpenShift GitOps with SSH access to the repository so its repo-server can clone it. The OpenShift GitOps `openshift-gitops` namespace and the `rhacs-operator` namespace/Central installation must already exist.

Apply the root Application with:

```sh
oc apply -k .
```

The Exec-into-Pod child retains the existing PolicyGenerator setup. Its Argo CD repo-server must have the PolicyGenerator plugin installed and available to Kustomize; `--enable-alpha-plugins` is enabled on that child Application.

## Disable the default policy

The Exec-into-Pod child runs an Argo CD `PreSync` hook Job that looks up **Kubernetes Actions: Exec into Pod** by exact name through the RHACS Central API. Before changing it, the Job requires exactly one match and verifies RHACS marks it as a system/default policy (`isDefault: true`); it fails without changing anything if either check fails. It then disables the policy using the ID returned by Central. The hook runs on each sync of that child app; sync the app again if the default policy is manually re-enabled.

The Job is temporary: Argo CD deletes it after a successful run (`HookSucceeded`) and removes a previous hook Job before creating the next one (`BeforeHookCreation`). A failed Job remains for inspection until the next sync.

Provision a Kubernetes Secret named `rhacs-central-api` in `rhacs-operator` before syncing the child app. It must contain:

| Key | Value |
| --- | --- |
| `central-url` | HTTPS base URL for RHACS Central, without a trailing path |
| `api-token` | RHACS API token with permission to read and modify policies |

Do not commit the token to Git. Use your cluster's secret-management mechanism to provision it. **For this isolated lab, the Job sets `CENTRAL_TLS_VERIFY` to `false`**, which disables both certificate-chain and hostname verification and prints a warning. Since the Job sends an API token, an intercepted connection could expose that token. Do not use this setting outside the lab.

To restore verification, set `CENTRAL_TLS_VERIFY` to `"true"` in the Job. The container then uses its trusted roots. If Central uses a private CA, create a ConfigMap named `rhacs-central-ca` in `rhacs-operator`, with the CA bundle stored under `ca.crt`:

```sh
oc create configmap rhacs-central-ca \
  -n rhacs-operator \
  --from-file=ca.crt=/path/to/central-ca-bundle.pem \
  --dry-run=client -o yaml | oc apply -f -
```

Include the CA certificate(s) that issued Central's certificate in PEM format. The Job mounts this ConfigMap when present and adds it to the system trust roots; TLS verification remains enabled. The Job has no Kubernetes API token or elevated pod privileges.

To disable another built-in policy, update `POLICY_NAME` in that example's `disable-system-policy-job.yaml` and adjust its Job name as appropriate.

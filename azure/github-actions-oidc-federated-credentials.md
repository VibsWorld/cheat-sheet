# GitHub Actions → Azure OIDC: Fixing `AADSTS700213` with Immutable Subject Claims

**Applies to:** Entra ID workload identity federation (federated identity credentials) used by
`azure/login` in GitHub Actions — including AKS deployments built from the standard
*"Deploy to Azure Kubernetes Service"* workflow template.

---

## TL;DR

If `azure/login` fails with:

```text
AADSTS700213: No matching federated identity record found for presented assertion subject
'repo:OWNER@OWNER_ID/REPO@REPO_ID:ref:refs/heads/main'.
```

…then the app registration's federated credential still trusts the **legacy name-based subject**
(`repo:OWNER/REPO:ref:refs/heads/main`). The repository has GitHub's **immutable subject claims**
enabled, so GitHub now sends a subject that includes the numeric owner and repository IDs.

**Fix:** update (or add) the federated credential on the app registration so its `subject` is the
exact immutable value GitHub presents.

---

## Why this happens

GitHub's original OIDC `sub` claim was name-based:

```text
repo:octo-org/octo-repo:ref:refs/heads/main
```

Because names can be renamed, transferred, or reused ("subject recycling"), GitHub introduced an
**immutable** format that appends the numeric owner ID and repository ID, joined with `@`:

```text
repo:<owner>@<owner_id>/<repo>@<repo_id>:ref:refs/heads/main
```

| | Legacy (mutable) | Immutable |
|---|---|---|
| Format | `repo:owner/repo:ref:refs/heads/main` | `repo:owner@ownerId/repo@repoId:ref:refs/heads/main` |
| Survives rename/transfer | ❌ | ✅ |
| Used by | repos that haven't opted in | repos created/renamed/transferred after 15 Jul 2026, or opted in |

Entra federated credentials match the `subject` **literally** — `AADSTS700213` means the string it
received matches no configured credential (issuer and audience are usually fine).

Check whether the repo emits immutable subjects:

```powershell
gh api repos/<owner>/<repo>/actions/oidc/customization/sub
```

```json
{"use_default":true,"use_immutable_subject":true,
 "sub_claim_prefix":"repo:VibsWorld@182768974/HelloWorldApp@1511442653"}
```

`sub_claim_prefix` is the authoritative part: append `:ref:refs/heads/<branch>` to get the expected
subject. The most reliable source is the workflow log itself — `azure/login` prints it:

```text
Federated token details:
 issuer - https://token.actions.githubusercontent.com
 subject claim - repo:VibsWorld@182768974/HelloWorldApp@1511442653:ref:refs/heads/master
```

---

## Prerequisites

- `az` CLI logged in to the target tenant (`az login`, then `az account show`).
- Permission to read **and** edit the app registration's federated credentials — **Application
  Administrator** (or Cloud Application Administrator) / ownership of the app registration.
- Permission to view the GitHub Actions run (`gh auth status`).
- The app registration's **object ID** (not just the client ID) for CLI commands.

---

## Step 1 — Capture the exact expected subject

Build it from the names + numeric IDs (owner ID and repo ID):

```powershell
$owner = "VibsWorld"
$repo  = "HelloWorldApp"

gh api "repos/$owner/$repo" --jq '{owner_id: .owner.id, repo_id: .id}'
# {"owner_id":182768974,"repo_id":1511442653}
```

Immutable subject for the `master` branch:

```text
repo:VibsWorld@182768974/HelloWorldApp@1511442653:ref:refs/heads/master
```

Or just copy the `subject claim -` line from the failed `Azure login` step (run log) — that is the
ground truth.

> **Do not guess.** Subject matching is case-sensitive, and the Azure portal accepts a wrong value
> silently; it only fails at token exchange.

---

## Step 2 — Find the app registration(s) holding the credential

### Azure portal

1. Open <https://entra.microsoft.com> → **Applications** → **App registrations** → **All applications**.
2. Search for the app (the one whose **Application (client) ID** equals the `AZURE_CLIENT_ID`
   repository secret), then open it.

### CLI

List every app registration and its federated-credential subjects:

```powershell
$apps = az ad app list --all --query "[].{appId:appId,displayName:displayName,id:id}" -o json | ConvertFrom-Json
foreach ($a in $apps) {
  $fics = az ad app federated-credential list --id $a.id -o json 2>$null | ConvertFrom-Json
  foreach ($f in $fics) {
    "{0} | {1} | {2} | {3}" -f $a.displayName, $a.appId, $f.name, $f.subject
  }
}
```

Look for rows whose subject is the **legacy** form for your repository.

---

## Step 3 — Apply the fix

### Option A — Azure portal (zero downtime, recommended)

Add the immutable credential **alongside** the old one, validate, then remove the old one.

1. **Entra admin center** → **Applications** → **App registrations** → select the app.
2. **Certificates & secrets** → **Federated credentials** tab → **Add credential**.
3. **Federated credential scenario:** `Other issuer`.
   > The *GitHub Actions deploying Azure resources* wizard builds the subject from
   > Organization / Repository / Entity type / branch **names** and has no field for the numeric IDs,
   > so it cannot produce the immutable subject. Use **Other issuer** and paste the subject.
4. **Issuer:** `https://token.actions.githubusercontent.com`
5. **Credential type:** `Explicit subject identifier`.
6. **Subject identifier:** paste the exact subject, e.g.
   `repo:VibsWorld@182768974/HelloWorldApp@1511442653:ref:refs/heads/master`
7. **Name:** e.g. `credsForGitHubWorkFlows-master-immutable`
8. **Audience:** `api://AzureADTokenExchange` (default)
9. **Add**.

Then run the workflow (Step 4). Once it is green, delete the old credential:
select the legacy row → **Delete**.

> **Editing the old credential in place via the portal is not possible for this change:** a
> credential created with the GitHub scenario reopens the same name-based wizard, which cannot
> express the `@<id>` segments. Either delete-and-recreate as above, or use the CLI (Option C) to
> update it in place.

### Option B — CLI: create a new credential alongside (zero downtime)

Save the credential body as `credential-immutable.json`:

```json
{
  "name": "credsForGitHubWorkFlows-master-immutable",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:VibsWorld@182768974/HelloWorldApp@1511442653:ref:refs/heads/master",
  "audiences": ["api://AzureADTokenExchange"],
  "description": "GitHub Actions OIDC - master branch (immutable subject)"
}
```

Then create it on each app registration:

```powershell
az ad app federated-credential create --id <app-object-id> --parameters .\credential-immutable.json
```

```bash
az ad app federated-credential create \
  --id <app-object-id> \
  --parameters ./credential-immutable.json
```

### Option C — CLI: update the existing credential in place (what was used here)

Keeps the credential name, so the old trust is replaced atomically:

```powershell
az ad app federated-credential update --id <app-object-id> `
  --federated-credential-id credsForGitHubWorkFlows-master `
  --parameters .\credential-immutable.json
```

```bash
az ad app federated-credential update \
  --id <app-object-id> \
  --federated-credential-id credsForGitHubWorkFlows-master \
  --parameters ./credential-immutable.json
```

> If no client secret was used in the workflow, workload identity federation (OIDC) is in play and
> this credential is the only thing that authenticates it. There is no downtime with `update`.

---

## Step 4 — Verify

Confirm the stored subject:

```powershell
az ad app federated-credential list --id <app-object-id> -o table
# or:
az ad app federated-credential show --id <app-object-id> `
  --federated-credential-id credsForGitHubWorkFlows-master -o json
```

Re-run the failed workflow and watch it:

```powershell
gh run rerun <run-id> --repo <owner>/<repo>
gh run watch <run-id> --repo <owner>/<repo> --exit-status
```

Expected: `Azure login` succeeds, then ACR build/push and the AKS deploy steps complete.

Confirm workloads on the cluster (works for private and public clusters, no local kubeconfig needed):

```powershell
az aks command invoke -g <resource-group> -n <cluster-name> `
  --command "kubectl get deploy,svc,pods -n <namespace> -o wide"
```

```bash
az aks command invoke --resource-group <resource-group> --name <cluster-name> \
  --command "kubectl get deploy,svc,pods -n <namespace> -o wide"
```

---

## Step 5 — Clean up

1. Delete the old name-based credential once the workflow is green:

   ```powershell
   az ad app federated-credential delete --id <app-object-id> `
     --federated-credential-id <old-credential-name-or-id>
   ```

2. Remove duplicate app registrations left over from retried wizard runs. They all carry the same
   role assignments, but only the one matching `AZURE_CLIENT_ID` is live.

---

## Worked example (HelloWorldApp → AKS)

| Item | Value |
|---|---|
| Repository | `VibsWorld/HelloWorldApp` |
| Owner ID / repo ID | `182768974` / `1511442653` |
| Expected subject (`master`) | `repo:VibsWorld@182768974/HelloWorldApp@1511442653:ref:refs/heads/master` |
| App registrations | `workflowapp-1798209464236` (`56c4f016-5a29-463c-8ecf-7ede32bfbf4b`), `workflowapp-1798218313349` (`fd533cf7-3c37-428c-b48e-29c991d9392e`) |
| Federated credential | `credsForGitHubWorkFlows-master` |
| AKS cluster / resource group | `test-aks-cluster` / `aks-demo` |
| ACR | `testaksclusterregistry` |
| Namespace | `hello-world-test-ns` |
| Failing run | Actions run `51819347037`, job `buildImage`, step `Azure login` |

Commands used to apply and verify:

```powershell
# Update the credential on both duplicate app registrations
foreach ($id in @('56c4f016-5a29-463c-8ecf-7ede32bfbf4b','fd533cf7-3c37-428c-b48e-29c991d9392e')) {
  az ad app federated-credential update --id $id `
    --federated-credential-id credsForGitHubWorkFlows-master `
    --parameters "C:\Users\<you>\AppData\Local\Temp\fic-immutable.json"
}
```

```powershell
# Verify subjects
foreach ($a in (az ad app list --all --query "[].{id:id,appId:appId,name:displayName}" -o json | ConvertFrom-Json)) {
  foreach ($f in (az ad app federated-credential list --id $a.id -o json | ConvertFrom-Json)) {
    "{0} | {1} | {2}" -f $a.name, $a.appId, $f.subject
  }
}

# Re-run and watch
gh run rerun 51819347037 --repo VibsWorld/HelloWorldApp
gh run watch 51819347037 --repo VibsWorld/HelloWorldApp --exit-status

# Confirm AKS deployment (2/2 pods, LoadBalancer service)
az aks command invoke -g aks-demo -n test-aks-cluster `
  --command "kubectl get deploy,svc,pods -n hello-world-test-ns -o wide"
```

Result: `buildImage` and `deploy` both green; deployment `hello-world-deploy` `2/2` ready;
service exposed on its `LoadBalancer` IP; `HTTP 200` from the app.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `AADSTS700213: No matching federated identity record found` | Subject (or issuer/audience) does not match exactly | Compare the `subject claim -` log line with `az ad app federated-credential list` output; subjects are **case-sensitive** |
| Same error immediately after the fix | Entra propagation delay | Wait a few minutes and re-run |
| Works on `push` but fails on PRs | Different subject per event | Add the `pull_request` subject (`repo:...:pull_request`) |
| Works on branch push but fails with environments | Environment-scoped subject | Add `repo:...:environment:<name>` |
| Workflow log shows the legacy subject while Azure has the immutable one (or vice versa) | Repo has/hasn't opted into immutable subjects | Keep credentials for **both** formats during migration; align with `sub_claim_prefix` |
| Portal accepted the value but login still fails | Portal saves any string without validation | Verify with the CLI that the subject is byte-for-byte correct |

**Do not disable immutable subjects to work around this.** Updating the federated credential is the
supported migration; the immutable subject is what protects against repository/owner name recycling.

Additional note: if the workflow uses **flexible federated identity credentials** (claims matching
expression), a GitHub credential must match `sub` **and** at least one of `repository_id` or
`repository_owner_id`.

---

## References

- [Migrate GitHub Actions federated credentials to immutable subjects — Microsoft Learn](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-github-immutable-subjects)
- [Add and manage app credentials in Microsoft Entra ID — Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials)
- [OpenID Connect reference (subject claims) — GitHub Docs](https://docs.github.com/en/actions/reference/security/oidc)
- [Immutable subject claims for GitHub Actions OIDC tokens — GitHub Changelog](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/)
- [Azure/login — OIDC and immutable subject guidance](https://github.com/Azure/login)
- [Configuring OpenID Connect in Azure — GitHub Docs](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure)

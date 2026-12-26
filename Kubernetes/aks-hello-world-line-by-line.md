# HelloWorldApp to AKS: Every Configuration Line Explained

This guide explains, line by line, the Azure Kubernetes Service (AKS) deployment configuration added to `VibsWorld/HelloWorldApp` by:

- Commit [`0e04180e482e30898a6f1c253a48c9c4b251517b`](https://github.com/VibsWorld/HelloWorldApp/commit/0e04180e482e30898a6f1c253a48c9c4b251517b) (`Create files`), which added the six files.
- Merge commit [`322baedc0da7ce11d5cd9e38669759f73863bc38`](https://github.com/VibsWorld/HelloWorldApp/commit/322baedc0da7ce11d5cd9e38669759f73863bc38), which brought those same changes into `master` through pull request #1. The merge commit did not add a second, different set of manifests.

**Documentation update:** `manifests/pdb.yaml` line 13 below shows the corrected selector, `app.kubernetes.io/name: hello-world-deploy`. The original generated file at commit `0e04180` used `app: hello-world-deploy`; the historical source link in the PDB section preserves that original version. All other quoted source lines are unchanged.

No prior Kubernetes or GitHub Actions knowledge is assumed. Blank lines are included in the tables as well, so every physical source line is accounted for.

## 1. The big picture

There are two different kinds of configuration here:

1. **GitHub Actions workflow** — `.github/workflows/hello-world-deploy.yml` automates the journey from source code to a running application: log in to Azure, build a container image, store it in Azure Container Registry (ACR), and deploy it to AKS.
2. **Kubernetes manifests** — the files under `manifests/` describe the desired running state: which pods to run, how to expose them, how to scale them, and how to handle configuration and disruptions.

| File | What it is responsible for |
|---|---|
| `.github/workflows/hello-world-deploy.yml` | CI/CD automation: ACR image build followed by AKS deployment |
| `manifests/deployment.yaml` | Runs the application container and maintains the desired number of pods |
| `manifests/service.yaml` | Gives the pods a stable network endpoint and requests an Azure load balancer |
| `manifests/configmap.yaml` | Holds non-secret environment configuration; currently empty |
| `manifests/hpa.yaml` | Automatically changes the pod count based on CPU utilization |
| `manifests/pdb.yaml` | Limits voluntary disruptions, such as node drains, for matching pods |

### The end-to-end journey

1. A push to `master`, or a manual workflow run, starts GitHub Actions.
2. GitHub's OpenID Connect (OIDC) token is exchanged for Azure access through a Microsoft Entra workload identity. No Azure client secret appears in this workflow.
3. `az acr build` builds `HelloWorldApp/Dockerfile` remotely in ACR. The repository root is the Docker build context.
4. ACR stores the image as `testaksclusterregistry.azurecr.io/hello-world-app-image:<git-commit-SHA>`.
5. A separate deployment job logs in to Azure, obtains AKS credentials, and configures `kubelogin` and `kubectl`.
6. The workflow validates that namespace `hello-world-test-ns` exists.
7. `Azure/k8s-deploy` applies the manifests and replaces the manifest's `:latest` image reference with the commit-SHA image built earlier.
8. Kubernetes creates or updates the pods. The Service routes traffic only to ready pods, the HorizontalPodAutoscaler can change the replica count, and the PodDisruptionBudget is intended to limit voluntary disruptions.

### A few terms used throughout

| Term | Beginner-friendly meaning |
|---|---|
| **Container image** | A packaged filesystem plus startup instructions for the application |
| **ACR** | Azure's private container-image registry; similar in purpose to Docker Hub, but integrated with Azure |
| **AKS** | Azure's managed Kubernetes service |
| **Pod** | The smallest deployable Kubernetes unit; here each pod runs one application container |
| **Deployment** | A Kubernetes controller that keeps the requested pods running and manages rolling updates |
| **Service** | A stable virtual IP/DNS name and port that forwards traffic to matching, ready pods |
| **Namespace** | A logical partition inside a Kubernetes cluster |
| **Manifest** | A YAML declaration of a Kubernetes object's desired state |
| **kubectl** | The Kubernetes command-line client |
| **kubeconfig** | Client configuration containing cluster and authentication context for `kubectl` |
| **GitHub Actions job** | A group of steps run on a fresh runner virtual machine |
| **OIDC** | A standards-based token exchange that lets this workflow prove its identity to Azure without storing a long-lived Azure password |

## 2. Important observations before reading the lines

These are properties of the configuration as committed, not changes made by this document:

1. **The PodDisruptionBudget selector matches the application pods.** Both `pdb.yaml` and the Deployment's pod template use `app.kubernetes.io/name: hello-world-deploy`, so the budget applies to those pods. It limits eligible voluntary disruptions; it does not prevent every crash, node failure, or outage.
2. **The Deployment asks for two replicas, but the HPA is allowed to reduce that to one.** Once the HPA controls the Deployment, `minReplicas: 1` governs the lower bound. Do not assume the workload will always remain at two pods.
3. **Namespace creation is disabled.** `ENABLENAMESPACECREATION: false` means namespace `hello-world-test-ns` must already exist. The workflow deliberately validates it before deployment.
4. **The `:latest` text in `deployment.yaml` is not the final CI/CD image tag.** The deployment action substitutes the ACR image tagged with the current Git commit SHA.
5. **The ConfigMap contains no values.** `data:` is an empty mapping, so `envFrom` currently imports no ConfigMap variables.
6. **The referenced Secret is optional and generically named.** A missing `secret-ref` does not prevent pod startup because `optional: true` is set.
7. **All health probes are TCP checks, not HTTP checks.** They prove that something accepts a TCP connection on port 80; they do not prove that a particular URL returns HTTP 200 or that the application is functionally healthy.
8. **The HPA and PDB manifests do not explicitly set `metadata.namespace`.** The workflow supplies namespace `hello-world-test-ns` to its deployment action. If applying these files manually, use the correct `kubectl --namespace` option or add the namespace explicitly; otherwise a manual apply can target the `default` namespace.
9. **The container drops all Linux capabilities and then adds twelve back.** `NET_BIND_SERVICE` is relevant because the non-root application binds to privileged port 80, but the complete added list is broader than a typical minimal web-application allowance. Any reduction should be tested against the application's actual needs.

---

## 3. `.github/workflows/hello-world-deploy.yml`

[View this exact source file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/.github/workflows/hello-world-deploy.yml)

This is a GitHub Actions workflow written in YAML. Lines beginning with `#` are comments. Expressions such as `${{ secrets.AZURE_CLIENT_ID }}` are evaluated by GitHub Actions before the relevant command or action runs.

### Lines 1–32: template documentation and prerequisites

| Line | Source | Explanation |
|---:|---|---|
| 1 | `# This workflow will build and push an application to a Azure Kubernetes Service (AKS) cluster when you push your code` | Comment summarizing the overall CI/CD purpose. In this particular file, the build is performed by ACR and the Kubernetes deployment is performed by a later job. |
| 2 | `#` | Empty comment line used as visual spacing. |
| 3 | `# This workflow assumes you have already created the target AKS cluster and have created an Azure Container Registry (ACR)` | The workflow does not create the AKS cluster or registry. Those Azure resources must be provisioned beforehand. |
| 4 | `# The ACR should be attached to the AKS cluster` | AKS must be authorized to pull images from ACR. Normally this integration grants the cluster identity the `AcrPull` role on the registry. It is separate from the workflow identity's permission to build images. |
| 5 | `# For instructions see:` | Introduces prerequisite documentation links. |
| 6 | `#   - https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal` | Link to an AKS walkthrough. `docs.microsoft.com` links generally redirect to the current `learn.microsoft.com` documentation. |
| 7 | `#   - https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal` | Link to instructions for creating and using ACR through the Azure portal. |
| 8 | `#   - https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration?tabs=azure-cli#configure-acr-integration-for-existing-aks-clusters` | Link to ACR/AKS integration instructions, specifically configuring an existing cluster. |
| 9 | `#   - https://github.com/Azure/aks-create-action` | Link to an Azure action related to AKS creation. This workflow does not invoke that action; it assumes the cluster already exists. |
| 10 | `#` | Empty comment line used as a separator. |
| 11 | `# To configure this workflow:` | Introduces values that must be customized for a repository and Azure environment. |
| 12 | `#` | Empty comment separator. |
| 13 | `# 1. Set the following secrets in your repository (instructions for getting these can be found at https://docs.microsoft.com/en-us/azure/developer/github/connect-from-azure?tabs=azure-cli%2Clinux):` | Explains that three Azure identity values must be stored as GitHub Actions repository secrets and links to setup instructions. Although their values are identifiers rather than passwords, keeping them in secrets avoids exposing environment-specific details in source. |
| 14 | `#    - AZURE_CLIENT_ID` | Names the secret containing the application/client ID of the Microsoft Entra service principal used by `azure/login`. |
| 15 | `#    - AZURE_TENANT_ID` | Names the secret containing the Microsoft Entra tenant/directory ID. |
| 16 | `#    - AZURE_SUBSCRIPTION_ID` | Names the secret containing the target Azure subscription ID. |
| 17 | `#` | Empty comment separator. |
| 18 | `# 2. Set the following environment variables (or replace the values below):` | Says the deployment-specific names and paths can be edited in the workflow's `env:` block. |
| 19 | `#    - ACR_RESOURCE_GROUP (resource group of your ACR)` | Documents the variable containing the registry's Azure resource-group name. |
| 20 | `#    - AZURE_CONTAINER_REGISTRY (name of your container registry / ACR)` | Documents the short ACR name, without `.azurecr.io`. |
| 21 | `#    - CLUSTER_NAME (name of the resource to deploy to - fleet name or managed cluster name)` | Documents the AKS resource name. The template supports both an AKS managed cluster and an AKS fleet resource. |
| 22 | `#    - CLUSTER_RESOURCE_GROUP (where your cluster is deployed)` | Documents the resource group containing the target cluster or fleet. |
| 23 | `#    - CLUSTER_RESOURCE_TYPE (type of resource to deploy to, either 'Microsoft.ContainerService/fleets' or 'Microsoft.ContainerService/managedClusters')` | Documents the Azure resource-type identifier used by the AKS context and deployment actions. |
| 24 | `#    - CONTAINER_NAME (name of the container image you would like to push up to your ACR)` | Despite the wording, this value is used as the image repository name, for example `hello-world-app-image`; it is not the Kubernetes container name. |
| 25 | `#    - DEPLOYMENT_MANIFEST_PATH (path to the manifest yaml for your deployment)` | Documents where the deployment action finds Kubernetes YAML. Here it is a directory containing several manifests, not one file. |
| 26 | `#    - DOCKER_FILE (path to your Dockerfile)` | Documents the Dockerfile path relative to the checked-out repository. |
| 27 | `#    - BUILD_CONTEXT_PATH (path to the context of your Dockerfile)` | Documents the files and directories sent as build context. The Dockerfile's `COPY` paths are resolved relative to this context. |
| 28 | `#    - NAMESPACE (namespace to deploy your application)` | Documents the target Kubernetes namespace. |
| 29 | `# For more information on GitHub Actions for Azure, refer to https://github.com/Azure/Actions` | Comment linking to Azure's GitHub Actions organization and related actions. |
| 30 | `# For more samples to get started with GitHub Action workflows to deploy to Azure, refer to https://github.com/Azure/actions-workflow-samples` | Comment linking to additional Azure workflow examples. |
| 31 | `# For more options with the actions used below please refer to https://github.com/Azure/login` | Comment pointing to the `azure/login` action, whose inputs and authentication modes control the login steps below. |
| 32 | *(blank)* | Separates the template comments from executable workflow configuration. |

### Lines 33–53: workflow name, triggers, and shared environment values

| Line | Source | Explanation |
|---:|---|---|
| 33 | `name: hello-world-deploy` | Sets the workflow's display name in the GitHub Actions UI and API. |
| 34 | *(blank)* | Visual separation. |
| 35 | `on:` | Starts the event-trigger configuration. GitHub runs this workflow only for the events declared beneath this key. |
| 36 | `push:` | Enables automatic runs when commits are pushed, subject to the branch filter on the next line. |
| 37 | `branches: ["master"]` | Restricts push-triggered runs to `master`. Pushes only to another branch do not start this workflow. |
| 38 | `workflow_dispatch:` | Enables the **Run workflow** button in GitHub Actions, allowing an authorized user to start a run manually. No manual inputs are defined. |
| 39 | *(blank)* | Visual separation. |
| 40 | `env:` | Defines environment variables available throughout the workflow, including both jobs and their shell steps. These are workflow configuration values, not the application's runtime environment variables. |
| 41 | `ACR_RESOURCE_GROUP: aks-demo` | Sets the resource group containing ACR to `aks-demo`. It is passed to `az acr build` with `-g`. |
| 42 | `AZURE_CONTAINER_REGISTRY: testaksclusterregistry` | Sets the ACR short name. The full registry hostname becomes `testaksclusterregistry.azurecr.io`. |
| 43 | `CONTAINER_NAME: hello-world-app-image` | Sets the ACR image repository name. A tag is appended after a colon when the image is built. |
| 44 | `CLUSTER_NAME: test-aks-cluster` | Identifies the target AKS managed cluster. |
| 45 | `CLUSTER_RESOURCE_GROUP: aks-demo` | Sets the resource group containing the AKS cluster. It can be the same as the ACR resource group, as it is here, but that is not required. |
| 46 | `CLUSTER_RESOURCE_TYPE: Microsoft.ContainerService/managedClusters` | Tells Azure actions that the target is a normal AKS managed cluster rather than an AKS fleet. This value also controls fleet-specific conditional behavior later. |
| 47 | `DEPLOYMENT_MANIFEST_PATH: "./manifests"` | Points to the directory containing all five Kubernetes manifests. `./` means relative to the repository root. |
| 48 | `DOCKER_FILE: "./HelloWorldApp/Dockerfile"` | Selects the application's Dockerfile. It is not the `.csproj` file or a Kubernetes manifest. |
| 49 | `BUILD_CONTEXT_PATH: "./"` | Uses the whole repository root as Docker build context. This matches Dockerfile paths such as `COPY ["HelloWorldApp/HelloWorldApp.csproj", ...]`. |
| 50 | `NAMESPACE: hello-world-test-ns` | Sets the namespace used by namespace commands and by the deployment action. Several manifests also contain this same namespace explicitly. |
| 51 | `ENABLENAMESPACECREATION: false` | Controls whether the **Create Namespace** step runs. Because it is false, that step is skipped and the namespace must pre-exist. |
| 52 | `AUTH_TYPE: SERVICE_PRINCIPAL` | Selects the service-principal authentication mode in `azure/login`. With client/tenant/subscription IDs, OIDC token permission, and no client secret, this setup uses a federated service-principal credential rather than a stored password. |
| 53 | *(blank)* | Separates global settings from job definitions. |

### Lines 54–81: the `buildImage` job

| Line | Source | Explanation |
|---:|---|---|
| 54 | `jobs:` | Starts the map of jobs. This workflow has two: `buildImage` and `deploy`. |
| 55 | `buildImage:` | Declares the first job's ID. The `deploy` job later refers to this exact ID in `needs`. |
| 56 | `permissions:` | Restricts the automatically issued GitHub `GITHUB_TOKEN` and OIDC capabilities for this job instead of relying on broader repository defaults. |
| 57 | `contents: read` | Allows reading repository contents, which `actions/checkout` needs. It does not grant write access to the repository. |
| 58 | `id-token: write` | Allows the job to request a GitHub OIDC identity token. Despite the word `write`, this does not write repository data; it permits token minting. Azure must separately trust that token through a federated credential. |
| 59 | `runs-on: ubuntu-latest` | Runs the job on a GitHub-hosted Ubuntu virtual machine. Each job gets a fresh runner environment. |
| 60 | `steps:` | Starts the ordered list of operations performed by this job. |
| 61 | `# Checks out the repository this file is in` | Comment explaining the next step. |
| 62 | `- uses: actions/checkout@v3` | Runs checkout action major version 3 to place the repository at the triggering commit onto the runner. Without this, subsequent relative Dockerfile and manifest paths would not exist. |
| 63 | *(blank)* | Visual separation between steps. |
| 64 | `# Logs in with your Azure credentials` | Comment explaining the next step. |
| 65 | `- name: Azure login` | Gives the login step a human-readable name shown in workflow logs. |
| 66 | `uses: azure/login@v2.2.0` | Runs version 2.2.0 of Azure's login action. It exchanges the configured identity information/OIDC token for an Azure CLI login context. |
| 67 | `with:` | Starts inputs passed specifically to `azure/login`. |
| 68 | `client-id: ${{ secrets.AZURE_CLIENT_ID }}` | Reads the Entra application/client ID from GitHub Actions secrets and passes it to the action. |
| 69 | `tenant-id: ${{ secrets.AZURE_TENANT_ID }}` | Supplies the Entra tenant in which that application identity resides. |
| 70 | `subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}` | Selects the Azure subscription used by subsequent Azure CLI commands. |
| 71 | `auth-type: ${{ env.AUTH_TYPE }}` | Resolves to `SERVICE_PRINCIPAL`, selecting the login action's service-principal flow. For the OIDC troubleshooting associated with this repository, see [GitHub Actions OIDC to Azure](../azure/github-actions-oidc-federated-credentials.md). |
| 72 | *(blank)* | Visual separation. |
| 73 | `# Logs into ACR` | Comment introducing registry authentication. |
| 74 | `- name: Log into ACR` | Names the registry-login step in the Actions UI. |
| 75 | `run: \|` | Starts a multi-line shell script. The YAML `|` block indicator preserves the following indented lines as separate shell lines. This block has one command. |
| 76 | `az acr login -n ${{ env.AZURE_CONTAINER_REGISTRY }}` | Runs the Azure CLI to authenticate the local Docker client to `testaksclusterregistry`. `-n` is the registry short name. The next step uses `az acr build`, which performs an ACR-hosted build, so a local Docker daemon is not needed for that build. |
| 77 | *(blank)* | Visual separation. |
| 78 | `# Builds and pushes an image up to your Azure Container Registry` | Comment summarizing the remote ACR build. |
| 79 | `- name: Build and push image to ACR` | Names the image-build step. |
| 80 | `run: \|` | Starts the multi-line shell block containing the build command. |
| 81 | `az acr build --image ${{ env.AZURE_CONTAINER_REGISTRY }}.azurecr.io/${{ env.CONTAINER_NAME }}:${{ github.sha }} --registry ${{ env.AZURE_CONTAINER_REGISTRY }} -g ${{ env.ACR_RESOURCE_GROUP }} -f "${{ env.DOCKER_FILE }}" "${{ env.BUILD_CONTEXT_PATH }}"` | Queues an ACR build task. `--image` sets the full image name and tag; `--registry` selects ACR; `-g` selects its resource group; `-f` selects the Dockerfile; and the final quoted build-context path supplies source files. `${{ github.sha }}` is the triggering commit's full SHA, so the resulting image tag identifies the exact source revision. See the expanded command immediately below. |

Line 81 is long, so its effective form is easier to read as:

```bash
az acr build \
  --image testaksclusterregistry.azurecr.io/hello-world-app-image:<full-git-commit-SHA> \
  --registry testaksclusterregistry \
  -g aks-demo \
  -f "./HelloWorldApp/Dockerfile" \
  "./"
```

Important distinctions:

- `--image ...:<SHA>` names the output image and makes this run's artifact traceable to a commit.
- `--registry testaksclusterregistry` names the ACR resource that performs and stores the build.
- `-g aks-demo` identifies that registry's resource group.
- `-f "./HelloWorldApp/Dockerfile"` points to the Dockerfile inside the uploaded context.
- The final `"./"` is not the Dockerfile directory; it is the repository-root build context.

### Lines 82–117: start the `deploy` job and obtain AKS credentials

| Line | Source | Explanation |
|---:|---|---|
| 82 | `deploy:` | Declares the second job at the same indentation level as `buildImage`. It deploys an already-built image rather than building the image itself. |
| 83 | `permissions:` | Defines this job's GitHub token permissions independently of the build job. |
| 84 | `actions: read` | Grants read access to GitHub Actions data. This template includes it for the deployment job; it is unrelated to Azure or Kubernetes RBAC. |
| 85 | `contents: read` | Allows this job to check out repository manifests. |
| 86 | `id-token: write` | Allows this job to request its own GitHub OIDC token for Azure login. Permissions do not carry over from the other job's runner. |
| 87 | `runs-on: ubuntu-latest` | Uses a new GitHub-hosted Ubuntu runner for deployment. |
| 88 | `needs: [buildImage]` | Creates a dependency on `buildImage`. By default, deployment starts only after that job succeeds; a failed image build prevents deployment. |
| 89 | `steps:` | Starts the deployment job's ordered steps. |
| 90 | `# Checks out the repository this file is in` | Comment explaining checkout. |
| 91 | `- uses: actions/checkout@v3` | Checks out the repository again because this is a different job on a fresh VM. This supplies `./manifests` to the deployment action. |
| 92 | *(blank)* | Visual separation. |
| 93 | `# Logs in with your Azure credentials` | Comment introducing the second Azure login. |
| 94 | `- name: Azure login` | Names the deployment job's Azure login step. |
| 95 | `uses: azure/login@v2.2.0` | Authenticates this fresh runner to Azure. The build job's login state is not shared with this runner. |
| 96 | `with:` | Starts the login action's inputs. |
| 97 | `client-id: ${{ secrets.AZURE_CLIENT_ID }}` | Passes the same Entra application/client ID used during build. |
| 98 | `tenant-id: ${{ secrets.AZURE_TENANT_ID }}` | Passes the Entra tenant ID. |
| 99 | `subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}` | Selects the Azure subscription. |
| 100 | `auth-type: ${{ env.AUTH_TYPE }}` | Selects service-principal authentication, using federated OIDC in this configuration. |
| 101 | *(blank)* | Visual separation. |
| 102 | `# Use kubelogin to configure your kubeconfig for Azure auth` | Comment explaining why the next action is needed: Kubernetes client credentials must work with Microsoft Entra authentication. |
| 103 | `- name: Set up kubelogin for non-interactive login` | Names the kubelogin setup step. Non-interactive means no browser prompt is needed in CI. |
| 104 | `uses: azure/use-kubelogin@v1` | Installs/configures `kubelogin`, a Kubernetes client-go credential plugin used to obtain Entra-backed AKS credentials. |
| 105 | `with:` | Starts inputs for the kubelogin setup action. |
| 106 | `kubelogin-version: 'v0.0.25'` | Pins kubelogin to version 0.0.25 so the runner uses a known release rather than implicitly selecting another version. |
| 107 | *(blank)* | Visual separation. |
| 108 | `# Retrieves your Azure Kubernetes Service cluster's kubeconfig file` | Comment explaining retrieval of cluster connection configuration. |
| 109 | `- name: Get K8s context` | Names the step that configures `kubectl` for the target AKS cluster. |
| 110 | `uses: azure/aks-set-context@v4` | Runs Azure's AKS context action. It obtains cluster credentials and writes/selects a Kubernetes context on the runner. |
| 111 | `with:` | Starts this action's inputs. |
| 112 | `resource-group: ${{ env.CLUSTER_RESOURCE_GROUP }}` | Resolves to `aks-demo`, telling Azure where to find the cluster resource. |
| 113 | `cluster-name: ${{ env.CLUSTER_NAME }}` | Resolves to `test-aks-cluster`. |
| 114 | `admin: 'false'` | Requests non-admin cluster credentials rather than AKS cluster-admin credentials. This is the more limited template choice; the associated identity still needs sufficient Kubernetes/RBAC rights to deploy. |
| 115 | `use-kubelogin: 'true'` | Asks the action to convert the retrieved kubeconfig to use `kubelogin`, enabling the non-interactive Entra authentication set up above. |
| 116 | `resource-type: ${{ env.CLUSTER_RESOURCE_TYPE }}` | Resolves to `Microsoft.ContainerService/managedClusters`, so the action targets a managed cluster rather than a fleet. |
| 117 | *(blank)* | Visual separation. |

### Lines 118–155: detect a private cluster and validate the namespace

A **private AKS cluster** has an API server that is not directly reachable over a public endpoint. A normal GitHub-hosted runner therefore cannot simply run `kubectl` against it. These steps use `az aks command invoke` for private clusters, which runs the requested `kubectl` command through Azure's AKS command feature instead of requiring direct runner-to-API-server network access.

| Line | Source | Explanation |
|---:|---|---|
| 118 | `# Checks if the AKS cluster is private` | Comment introducing private-cluster detection. |
| 119 | `- name: Is private cluster` | Names the detection step. |
| 120 | `if: ${{ env.CLUSTER_RESOURCE_TYPE != 'Microsoft.ContainerService/fleets' }}` | Runs detection only when the target is not a fleet. For this managed-cluster configuration the expression is true. |
| 121 | `id: isPrivate` | Assigns the step an ID so later expressions can read `steps.isPrivate.outputs.PRIVATE_CLUSTER`. |
| 122 | `run: \|` | Starts a multi-line Bash script on the Ubuntu runner. |
| 123 | `result=$(az aks show --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --query "apiServerAccessProfile.enablePrivateCluster")` | Reads the target AKS resource and uses a JMESPath query to extract only `enablePrivateCluster`. `$(...)` captures the command output in shell variable `result`; the expected value is `true` or `false`. |
| 124 | `echo "PRIVATE_CLUSTER=$result" >> "$GITHUB_OUTPUT"` | Writes a `NAME=value` record to GitHub's special step-output file. `>>` appends rather than overwrites. Later steps can then read the output through `steps.isPrivate.outputs.PRIVATE_CLUSTER`. |
| 125 | *(blank)* | Visual separation. |
| 126 | `# Create Namespace` | Comment introducing optional namespace creation. |
| 127 | `- name: Create Namespace` | Names the namespace-creation step. |
| 128 | `if: ${{ env.ENABLENAMESPACECREATION == 'true' }}` | Runs only when the environment value is the string `true`. The committed value is `false`, so this entire step is currently skipped. |
| 129 | `run: \|` | Starts the multi-line namespace-creation script. |
| 130 | `if [ ${{ steps.isPrivate.outputs.PRIVATE_CLUSTER}} == 'true' ]; then` | Starts a Bash conditional that compares the previous step's output with `true`. The spacing before `}}` does not change expression evaluation. |
| 131 | `command_id=$(az aks command invoke --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command "kubectl get namespace ${{ env.NAMESPACE }} \|\| kubectl create namespace ${{ env.NAMESPACE }}" --query id -o tsv)` | Private-cluster path: asks AKS to get the namespace or create it if the get fails, extracts the asynchronous command's ID, and stores that ID in `command_id`. `-o tsv` outputs a plain, tab-separated value suitable for a shell variable. |
| 132 | `result=$(az aks command result --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command-id $command_id)` | Retrieves the full result of that invoked AKS command and stores it for logging. |
| 133 | `echo "Command Result: $result"` | Prints the AKS command result to the workflow log for diagnosis. |
| 134 | `exitCode=$(az aks command result --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command-id $command_id --query exitCode -o tsv)` | Retrieves the same command result again, but extracts only its process exit code. Zero normally means success; nonzero means failure. |
| 135 | `if [ $exitCode -ne 0 ]; then` | Tests whether the remote command failed. `-ne` is Bash's numeric “not equal” operator. |
| 136 | `exit $exitCode` | Exits the script with the remote command's nonzero code, causing the GitHub Actions step to fail instead of continuing silently. |
| 137 | `fi` | Closes the inner exit-code conditional. |
| 138 | `else` | Selects the non-private/public-cluster path. |
| 139 | `kubectl get namespace ${{ env.NAMESPACE }} || kubectl create namespace ${{ env.NAMESPACE }}` | Runs `kubectl` directly from the runner. If the get succeeds, creation is skipped; if it fails, the shell runs create because `||` means “run the right side only when the left side fails.” |
| 140 | `fi` | Closes the private-versus-public conditional. |
| 141 | *(blank)* | Visual separation. |
| 142 | `# Validate Namespace exists` | Comment introducing an unconditional validation step. |
| 143 | `- name: Validate Namespace Exists` | Names the validation step. Unlike creation, this runs whether or not namespace creation is enabled. |
| 144 | `run: \|` | Starts the multi-line validation script. |
| 145 | `if [ ${{ steps.isPrivate.outputs.PRIVATE_CLUSTER}} == 'true' ]; then` | Again chooses the remote AKS command path for a private cluster. |
| 146 | `command_id=$(az aks command invoke --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command "kubectl get namespace ${{ env.NAMESPACE }}" --query id -o tsv)` | Private path: invokes only `kubectl get namespace hello-world-test-ns` through AKS and captures the command ID. There is no create fallback here. |
| 147 | `result=$(az aks command result --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command-id $command_id)` | Retrieves the full remote validation result. |
| 148 | `echo "Command Result: $result"` | Writes that result to the Actions log. |
| 149 | `exitCode=$(az aks command result --resource-group ${{ env.CLUSTER_RESOURCE_GROUP }} --name ${{ env.CLUSTER_NAME }} --command-id $command_id --query exitCode -o tsv)` | Extracts the remote `kubectl get` exit code. |
| 150 | `if [ $exitCode -ne 0 ]; then` | Checks for a failed namespace lookup. |
| 151 | `exit $exitCode` | Fails the workflow step if the namespace cannot be found or queried successfully. |
| 152 | `fi` | Closes the exit-code conditional. |
| 153 | `else` | Starts the direct/public-cluster path. |
| 154 | `kubectl get namespace ${{ env.NAMESPACE }}` | Directly verifies that `hello-world-test-ns` exists and is accessible. A failed `kubectl` command returns nonzero and fails the step. |
| 155 | `fi` | Closes the private-versus-public conditional. |
| 156 | *(blank)* | Separates namespace preparation from application deployment. |

This design prevents a confusing deployment later: with automatic creation disabled, a missing namespace is detected explicitly before manifests are applied.

### Lines 157–171: apply the application manifests

| Line | Source | Explanation |
|---:|---|---|
| 157 | `# Deploys application based on given manifest  file` | Comment introducing deployment. In practice the configured path is a directory containing multiple YAML files. |
| 158 | `- name: Deploys application` | Names the final step. |
| 159 | `uses: Azure/k8s-deploy@v5` | Runs major version 5 of Azure's Kubernetes deployment action. It handles manifest application, image substitution, and deployment-related checks rather than being only a raw `kubectl apply` alias. |
| 160 | `with:` | Starts inputs to `Azure/k8s-deploy`. |
| 161 | `action: deploy` | Selects the action's deploy operation, as opposed to other operations supported by that action. |
| 162 | `manifests: ${{ env.DEPLOYMENT_MANIFEST_PATH }}` | Resolves to `./manifests`, so the action consumes the Deployment, Service, ConfigMap, HPA, and PDB YAML files there. |
| 163 | `images: \|` | Starts a multi-line list of container images to substitute into manifests. A list allows more than one image in other projects; this file supplies one. |
| 164 | `${{ env.AZURE_CONTAINER_REGISTRY }}.azurecr.io/${{ env.CONTAINER_NAME }}:${{ github.sha }}` | Produces `testaksclusterregistry.azurecr.io/hello-world-app-image:<commit-SHA>`. This matches the image built in `buildImage` and replaces the compatible image reference in the Deployment, so deployment uses this exact commit's image rather than relying on mutable `latest`. |
| 165 | `resource-group: ${{ env.CLUSTER_RESOURCE_GROUP }}` | Supplies `aks-demo` so the action can identify the target Azure cluster resource and handle cluster-specific operations. |
| 166 | `name: ${{ env.CLUSTER_NAME }}` | Supplies the target cluster name, `test-aks-cluster`. |
| 167 | `private-cluster: ${{ steps.isPrivate.outputs.PRIVATE_CLUSTER == 'true' }}` | Converts the detection output into a Boolean expression: true only when the text equals `true`. The action then uses behavior appropriate to a private or public cluster. |
| 168 | `namespace: ${{ env.NAMESPACE }}` | Targets `hello-world-test-ns`. It also supplies the namespace for namespaced manifests that do not explicitly contain `metadata.namespace`, such as the HPA and PDB in this set. |
| 169 | `resource-type: ${{ env.CLUSTER_RESOURCE_TYPE }}` | Tells the action that this is an AKS managed cluster. |
| 170 | `annotate-namespace: ${{ env.CLUSTER_RESOURCE_TYPE != 'Microsoft.ContainerService/fleets' }}` | For a managed cluster this expression is true, allowing the action to annotate the namespace with deployment/workflow metadata for traceability. For a fleet target it would be false. |
| 171 | *(blank)* | Trailing blank line at the end of the workflow file; it has no runtime effect. |

---

## 4. `manifests/configmap.yaml`

[View this exact source file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/manifests/configmap.yaml)

A ConfigMap stores non-confidential configuration as key/value pairs. This one currently defines metadata but no actual values.

| Line | Source | Explanation |
|---:|---|---|
| 1 | `apiVersion: v1` | Uses Kubernetes' core `v1` API group, where ConfigMaps are defined. |
| 2 | `kind: ConfigMap` | Declares that this YAML creates or updates a ConfigMap object. |
| 3 | `metadata:` | Starts identifying and classifying information about the object, separate from its configuration payload. |
| 4 | `name: hello-world-deploy-config` | Names the ConfigMap. The Deployment's `configMapRef` uses this exact name. |
| 5 | `namespace: hello-world-test-ns` | Places it in `hello-world-test-ns`. A pod can reference a ConfigMap only in its own namespace. |
| 6 | `labels:` | Starts metadata labels used for identification, grouping, and selection. |
| 7 | `app.kubernetes.io/name: hello-world-deploy` | Applies the Kubernetes recommended application-name label. Here it identifies the ConfigMap as belonging to this application. |
| 8 | `kubernetes.azure.com/generator: devhub` | Records that Azure Dev Hub generated the resource. This is informational metadata, not an instruction that changes pod behavior. |
| 9 | `data:` | Starts the ConfigMap's key/value data map but gives it no children. It therefore represents an empty map: there are currently no environment variables to import. A future entry would look like `ASPNETCORE_ENVIRONMENT: Production` indented beneath this key. |

Do not put passwords, tokens, or connection-string secrets in a ConfigMap; use an appropriate Secret or external secret-management integration instead.

---

## 5. `manifests/deployment.yaml`

[View this exact source file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/manifests/deployment.yaml)

This is the main workload definition. A Deployment creates a ReplicaSet, and the ReplicaSet maintains pods from the embedded pod template. Changing the pod template causes a rolling update; changing only a Deployment metadata label does not inherently recreate every pod.

### Lines 1–18: Deployment identity, replica count, and pod template

| Line | Source | Explanation |
|---:|---|---|
| 1 | `apiVersion: apps/v1` | Uses the `apps/v1` Kubernetes API, which contains workload controllers such as Deployments. |
| 2 | `kind: Deployment` | Declares a Deployment object. It manages pod replicas and rolling replacement when the pod template changes. |
| 3 | `metadata:` | Starts the Deployment object's own metadata. |
| 4 | `name: hello-world-deploy` | Names the Deployment. The HPA's `scaleTargetRef` later targets this name. |
| 5 | `labels:` | Starts labels attached to the Deployment object itself. These are distinct from pod labels further down. |
| 6 | `app.kubernetes.io/name: hello-world-deploy` | Labels the Deployment with the application name. |
| 7 | `kubernetes.azure.com/generator: devhub` | Marks the Deployment as generated by Azure Dev Hub. |
| 8 | `namespace: hello-world-test-ns` | Explicitly places the Deployment and its created pods in `hello-world-test-ns`. |
| 9 | `spec:` | Starts the desired-state specification for the Deployment controller. |
| 10 | `replicas: 2` | Initially requests two identical pods for availability and capacity. Because an HPA targets this Deployment, the autoscaler can subsequently change this value within its configured range of one to five. |
| 11 | `selector:` | Starts the rule identifying which pods belong to this Deployment. |
| 12 | `matchLabels:` | Selects pods whose labels include all the exact key/value pairs listed below. |
| 13 | `app.kubernetes.io/name: hello-world-deploy` | Defines the Deployment's pod selector. It must match the pod-template label on line 17; changing a Deployment selector after creation is not normally allowed. |
| 14 | `template:` | Starts the blueprint used whenever the Deployment needs to create a pod. |
| 15 | `metadata:` | Starts metadata for pods created from this template, not for the Deployment itself. |
| 16 | `labels:` | Starts labels attached to every created pod. Services, anti-affinity, and other selectors can use these labels. |
| 17 | `app.kubernetes.io/name: hello-world-deploy` | Labels each pod so it matches the Deployment selector, Service selector, scheduling selectors, and the corrected PDB selector. |
| 18 | `spec:` | Starts the pod specification: containers, probes, security settings, scheduling preferences, and related runtime behavior. |

### Lines 19–37: container image, port, resources, and environment sources

| Line | Source | Explanation |
|---:|---|---|
| 19 | `containers:` | Starts the list of containers in each pod. This pod template has one application container and no sidecars. |
| 20 | `- name: hello-world-deploy` | Adds the first container and names it `hello-world-deploy`. Container names must be unique within the pod. |
| 21 | `image: testaksclusterregistry.azurecr.io/hello-world-app-image:latest` | Specifies the ACR image used if this manifest is applied without an image override. The CI/CD action substitutes the same repository with the current commit-SHA tag. `latest` is only a tag name, not a guarantee of which bytes are newest. |
| 22 | `imagePullPolicy: Always` | Tells the kubelet to ask the registry and resolve/pull the image whenever it launches the container, rather than relying only on a cached image. This is especially significant for mutable tags such as `latest`; with a unique SHA tag it also forces registry resolution on launch. |
| 23 | `ports:` | Starts the container's declared port list. |
| 24 | `- containerPort: 80` | Declares that the application listens on TCP port 80 inside the container. This alone does not expose it externally; the Service and Azure load balancer provide access. It agrees with the Dockerfile's `ASPNETCORE_HTTP_PORTS=80` and `EXPOSE 80`. |
| 25 | `resources:` | Starts CPU and memory scheduling/enforcement settings for this container. |
| 26 | `requests:` | Starts the amounts Kubernetes uses for scheduling and resource accounting. A node must have enough allocatable unrequested capacity for the pod to be scheduled there. |
| 27 | `cpu: "0.5"` | Requests half of one logical CPU core per pod. This value is also the denominator for the HPA's CPU-utilization calculation. |
| 28 | `memory: "0.5Gi"` | Requests 0.5 gibibytes of memory, equivalent to 512 MiB. `Gi`/`Mi` are binary units, unlike decimal `G`/`M`. |
| 29 | `limits:` | Starts maximum resource amounts enforced by the container runtime. CPU overuse can cause throttling; exceeding the memory limit can cause the container to be terminated with an out-of-memory event. |
| 30 | `cpu: "1"` | Allows the container to use up to one logical CPU core, subject to node pressure and runtime enforcement. |
| 31 | `memory: "1Gi"` | Sets a one-gibibyte memory ceiling per application container. With two initial pods, requests total 1 CPU and 1 GiB, while limits total 2 CPUs and 2 GiB, before counting any other pod overhead. |
| 32 | `envFrom:` | Starts a list of sources whose key/value entries should be imported wholesale as environment variables. This differs from `env`, which defines variables one at a time. |
| 33 | `- configMapRef:` | Adds a ConfigMap as the first environment source. |
| 34 | `name: hello-world-deploy-config` | Selects the ConfigMap declared in `configmap.yaml`. Because its `data` map is empty, this reference currently imports no values. |
| 35 | `- secretRef:` | Adds a Kubernetes Secret as a second environment source. Secret values become environment variables in the container. |
| 36 | `name: secret-ref` | Selects a Secret literally named `secret-ref` in the pod namespace. No Secret with that name is defined in these five manifests, so it must be supplied separately if used. |
| 37 | `optional: true` | Allows the container to start when `secret-ref` does not exist. Without this option, a missing required Secret reference would prevent normal container startup. The application must therefore tolerate any expected secret variables being absent. |

### Lines 38–56: startup, readiness, and liveness probes

The three probes answer different questions:

- **Startup:** Has a slow-starting application finished starting? Until startup succeeds, liveness and readiness probing are held back so an application is not killed merely for starting slowly.
- **Readiness:** Should this pod receive Service traffic now? Failure removes the pod from ready endpoints but does not itself restart the container.
- **Liveness:** Is the container stuck and worth restarting? Repeated failure causes the kubelet to restart the container.

All three here open a TCP connection to port 80. They do not issue an HTTP request, inspect a response body, or require HTTP 200.

| Line | Source | Explanation |
|---:|---|---|
| 38 | `livenessProbe:` | Starts the liveness-check configuration for this container. |
| 39 | `tcpSocket:` | Chooses a TCP-socket probe rather than an HTTP GET, gRPC, or command probe. |
| 40 | `port: 80` | Attempts the TCP connection to container port 80. Unspecified liveness timing fields use Kubernetes defaults: initial delay 0 seconds, period 10 seconds, timeout 1 second, one success to pass, and three failures to fail. |
| 41 | `readinessProbe:` | Starts the readiness-check configuration. Its result controls whether the pod is ready for Service traffic. |
| 42 | `tcpSocket:` | Uses a TCP connection for readiness. An HTTP endpoint would be needed to check application-level health. |
| 43 | `port: 80` | Checks the same application port declared on line 24. |
| 44 | `periodSeconds: 5` | Runs the readiness check every five seconds after its applicable startup timing. |
| 45 | `timeoutSeconds: 5` | Allows up to five seconds for each TCP readiness attempt before treating that attempt as timed out. |
| 46 | `failureThreshold: 1` | A single failed readiness attempt marks the pod unready. This reacts quickly but provides no tolerance for a transient failed check. |
| 47 | `successThreshold: 1` | One successful readiness attempt marks an unready pod ready again. |
| 48 | `initialDelaySeconds: 3` | Waits three seconds before normal readiness-delay timing begins. Startup-probe behavior also affects when liveness/readiness can take effect. |
| 49 | `startupProbe:` | Starts a probe dedicated to application startup, protecting slow startup from premature liveness restarts. |
| 50 | `tcpSocket:` | Uses a TCP connection for startup detection. |
| 51 | `port: 80` | Considers startup successful when the container accepts a connection on port 80. |
| 52 | `periodSeconds: 10` | Attempts the startup check every ten seconds. |
| 53 | `timeoutSeconds: 1` | Allows one second for each startup connection attempt. |
| 54 | `failureThreshold: 3` | Allows three failed startup attempts before treating startup as failed and restarting the container. With a ten-second period this gives roughly thirty seconds of probe opportunities, not an exact thirty-second wall-clock guarantee when connection timing and implementation details are included. |
| 55 | `successThreshold: 1` | Requires one successful startup attempt. For startup and liveness probes, Kubernetes supports only a success threshold of one. |
| 56 | `initialDelaySeconds: 0` | Adds no extra delay before startup probing begins. The container still gets whatever time its process naturally takes to start listening. |

### Lines 57–75: container security context and Linux capabilities

`securityContext` configures privilege and isolation settings. Linux capabilities divide traditional root privileges into smaller permissions. `drop: ALL` starts by removing all of them; `add:` then grants the named capabilities back.

| Line | Source | Explanation |
|---:|---|---|
| 57 | `securityContext:` | Starts container-level security settings. These settings apply to this application container rather than being a namespace-wide policy. |
| 58 | `seccompProfile:` | Starts secure-computing-mode configuration, which filters available Linux system calls. |
| 59 | `type: RuntimeDefault` | Uses the container runtime's default seccomp profile. This generally blocks system calls considered unsafe or unnecessary without requiring a custom profile in the repository. |
| 60 | `capabilities:` | Starts Linux capability changes for the container. |
| 61 | `drop:` | Starts the list of capabilities to remove. |
| 62 | `- ALL` | Drops all Linux capabilities first, establishing a reduced-privilege baseline before selected capabilities are added back. |
| 63 | `add:` | Starts the list of capabilities to grant after the drop operation. |
| 64 | `- AUDIT_WRITE` | Allows writing records to the Linux kernel audit log. It does not grant permission to read or control the whole audit subsystem. |
| 65 | `- CHOWN` | Allows changing file user and group ownership in cases where an unprivileged process could not. |
| 66 | `- DAC_OVERRIDE` | Allows bypassing many Linux discretionary file read/write/execute permission checks. This is a broad file-access capability. |
| 67 | `- FOWNER` | Relaxes several ownership checks on filesystem operations that otherwise require the process's effective user ID to match the object's owner. |
| 68 | `- FSETID` | Modifies handling of set-user-ID/set-group-ID file bits, including preventing some of those bits from being cleared when a file is changed. |
| 69 | `- KILL` | Allows sending signals to processes in cases that would normally fail the real/effective user-ID permission checks. Its effect remains constrained by the container's process and namespace isolation. |
| 70 | `- MKNOD` | Allows creating special device files with `mknod`. Creating a device node does not by itself remove other container/device isolation controls. |
| 71 | `- NET_BIND_SERVICE` | Allows binding a socket to privileged ports below 1024. This is directly relevant because the Dockerfile switches to a non-root user and ASP.NET Core listens on port 80. |
| 72 | `- SETPCAP` | Allows certain modifications and transfers of process capability sets. It is security-sensitive and broader than simply binding a web port. |
| 73 | `- SETGID` | Allows privileged changes to process group IDs and group-related settings. |
| 74 | `- SETUID` | Allows privileged changes to process user IDs, including UID transitions not permitted to an ordinary process. |
| 75 | `- SYS_CHROOT` | Allows use of the `chroot` system call to change a process's root-directory view. Container filesystem isolation still applies separately. |

The list should be read literally: dropping `ALL` does not result in a capability-free container because the following twelve capabilities are explicitly added back. A least-privilege review can test which entries the application actually needs, with `NET_BIND_SERVICE` being the clearest match to the current port/non-root setup.

### Lines 76–91: spreading pods across nodes

This file uses two complementary soft scheduling mechanisms:

- **Pod anti-affinity** expresses a preference not to place a pod on a node already running another pod from this application.
- **Topology spread constraints** ask the scheduler to keep the difference in matching pod counts across nodes to at most one where possible.

Neither setting guarantees availability-zone distribution because the topology key here is `kubernetes.io/hostname` (individual nodes), not a zone label. Both can be overridden when scheduling constraints cannot otherwise be satisfied.

| Line | Source | Explanation |
|---:|---|---|
| 76 | `affinity:` | Starts pod scheduling affinity rules at the pod-spec level. |
| 77 | `podAntiAffinity:` | Selects rules about keeping this pod away from other matching pods. |
| 78 | `preferredDuringSchedulingIgnoredDuringExecution:` | Uses soft preferences rather than mandatory requirements. The scheduler tries to honor them at placement time, and Kubernetes does not evict an already-running pod merely because the preference later stops being satisfied. |
| 79 | `- weight: 100` | Adds one preferred anti-affinity term with weight 100. Weights matter relative to other scheduling preferences; a larger weight makes this preference more influential. |
| 80 | `podAffinityTerm:` | Starts the actual matching/topology rule used by this anti-affinity preference. Despite the field name, it is nested under anti-affinity and therefore expresses separation rather than co-location. |
| 81 | `topologyKey: kubernetes.io/hostname` | Defines each topology domain as one node hostname. The scheduler prefers a node that does not already host a matching application pod. |
| 82 | `labelSelector:` | Starts the selector that identifies the other pods to avoid co-locating with. |
| 83 | `matchLabels:` | Uses exact label matching for that selector. |
| 84 | `app.kubernetes.io/name: hello-world-deploy` | Matches the other pods from this Deployment through their pod-template label. |
| 85 | `topologySpreadConstraints:` | Starts a separate list of topology-spreading rules. |
| 86 | `- maxSkew: 1` | Adds a rule with a target maximum skew of one: across eligible node domains, matching pod counts should differ by no more than one when the rule can be satisfied. |
| 87 | `topologyKey: kubernetes.io/hostname` | Applies that skew calculation per node rather than per rack, region, or availability zone. |
| 88 | `whenUnsatisfiable: ScheduleAnyway` | Makes spreading best-effort. If perfect placement cannot satisfy the constraint, Kubernetes may still schedule the pod instead of leaving it pending. |
| 89 | `labelSelector:` | Starts the selector identifying pods counted by this spread constraint. |
| 90 | `matchLabels:` | Chooses exact label matching. |
| 91 | `app.kubernetes.io/name: hello-world-deploy` | Counts pods carrying the application pod label, so the rule spreads replicas of this application across nodes. |

Other Deployment behavior not written in this file uses Kubernetes defaults. For example, the default update strategy is normally `RollingUpdate`, with default surge/unavailability settings, rather than recreating every pod simultaneously.

---

## 6. `manifests/service.yaml`

[View this exact source file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/manifests/service.yaml)

Pods can be replaced and receive new IP addresses. A Service provides a stable virtual IP and DNS name and forwards traffic to matching ready pods. `type: LoadBalancer` additionally asks the cloud provider to provision external load-balancing infrastructure; on standard AKS this normally results in an Azure Load Balancer and a public external IP unless internal-load-balancer annotations are added.

| Line | Source | Explanation |
|---:|---|---|
| 1 | `apiVersion: v1` | Uses Kubernetes' core `v1` API, where Services are defined. |
| 2 | `kind: Service` | Declares a Service object. |
| 3 | `metadata:` | Starts the Service's identity and metadata. |
| 4 | `name: hello-world-deploy` | Names the Service. Inside the namespace, Kubernetes DNS can resolve this service name; the name does not itself have to equal the Deployment name, although keeping them aligned is convenient here. |
| 5 | `namespace: hello-world-test-ns` | Places the Service in the same namespace as the application pods. |
| 6 | `labels:` | Starts labels on the Service object itself. |
| 7 | `app.kubernetes.io/name: hello-world-deploy` | Labels the Service as part of this application. This metadata label is separate from the traffic selector below. |
| 8 | `kubernetes.azure.com/generator: devhub` | Records Azure Dev Hub as the manifest generator. |
| 9 | `spec:` | Starts network behavior and pod-selection configuration. |
| 10 | `type: LoadBalancer` | Requests a cloud load balancer in addition to the Service's internal cluster IP. It makes the application externally reachable when the Azure load balancer and health probes are ready; cloud networking and cost implications apply. |
| 11 | `selector:` | Starts the rule choosing destination pods. The Service's endpoints are derived from matching pods and their readiness state. |
| 12 | `app.kubernetes.io/name: hello-world-deploy` | Matches the pod-template label on line 17 of `deployment.yaml`, so traffic is sent to those application pods. The corrected PDB uses the same key/value pair, but for selecting pods covered by a disruption budget rather than for routing traffic. |
| 13 | `ports:` | Starts the list of Service ports. Multiple ports could be declared for other applications; this one exposes only HTTP port 80. |
| 14 | `- protocol: TCP` | Adds a port mapping using TCP, which HTTP/1.1 and normal HTTP traffic use. |
| 15 | `port: 80` | Exposes port 80 on the Service's virtual IP and, through the load balancer configuration, on its external entry point. Clients therefore use URLs such as `http://<external-IP>/` without specifying another port. |
| 16 | `targetPort: 80` | Forwards accepted traffic to port 80 on selected pods/containers. Service `port` and container `targetPort` can differ in general, but both are 80 here. No TLS/HTTPS port is configured in this manifest. |

---

## 7. `manifests/hpa.yaml`

[View this exact source file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/manifests/hpa.yaml)

A HorizontalPodAutoscaler (HPA) changes the **number of pods**, rather than increasing CPU/memory in an existing pod. This HPA scales the Deployment based on average CPU utilization. CPU metrics must be available in the cluster, commonly through Metrics Server, and the container's CPU request on `deployment.yaml` line 27 is essential to the utilization calculation.

| Line | Source | Explanation |
|---:|---|---|
| 1 | `apiVersion: autoscaling/v2` | Uses the stable `autoscaling/v2` API, which supports the resource-metric configuration shown below. |
| 2 | `kind: HorizontalPodAutoscaler` | Declares an HPA object. |
| 3 | `metadata:` | Starts the HPA's identity and metadata. |
| 4 | `name: hello-world-deploy` | Names the HPA. It may share the Deployment's name because they are different resource kinds, although they must still be linked by `scaleTargetRef`. |
| 5 | `labels:` | Starts labels attached to the HPA object. |
| 6 | `app.kubernetes.io/name: hello-world-deploy` | Labels the HPA with the application name for organization and discovery. |
| 7 | `app.kubernetes.io/part-of: hello-world-deploy-project` | Adds the recommended “part of” label to group this object into a larger logical application/project. This label does not perform scaling or pod selection. |
| 8 | `kubernetes.azure.com/generator: devhub` | Records Azure Dev Hub as the generator. |
| 9 | `spec:` | Starts autoscaling behavior. There is no `metadata.namespace` line in this file; the workflow supplies the target namespace during deployment. |
| 10 | `scaleTargetRef:` | Starts the reference to the scalable workload controlled by this HPA. |
| 11 | `apiVersion: apps/v1` | Identifies the target object's API version, matching the Deployment. |
| 12 | `kind: Deployment` | Says the target is a Deployment, whose replica count the HPA may update. |
| 13 | `name: hello-world-deploy` | Selects the Deployment named `hello-world-deploy` in the HPA's namespace. |
| 14 | `minReplicas: 1` | Prevents the HPA from scaling below one pod. This also means it may scale the Deployment down from its initially declared two replicas to one when utilization is low, so one replica is not high availability. |
| 15 | `maxReplicas: 5` | Caps scaling at five pods, limiting maximum replica-driven compute/resource consumption for this target. |
| 16 | `metrics:` | Starts the list of signals used to make scaling decisions. This HPA has one CPU metric. |
| 17 | `- type: Resource` | Adds a resource metric sourced from pod resource usage, as opposed to an external or custom application metric. |
| 18 | `resource:` | Starts the resource-specific metric configuration. |
| 19 | `name: cpu` | Measures CPU use. This file does not configure memory-based scaling. |
| 20 | `target:` | Starts the desired CPU level used by the scaling algorithm. |
| 21 | `type: Utilization` | Interprets the target as a percentage of requested CPU rather than an absolute CPU quantity. |
| 22 | `averageUtilization: 80` | Targets average CPU utilization of 80% across current pods. Because each pod requests 0.5 CPU, the per-pod target corresponds to about 0.4 CPU on average. Sustained higher usage tends to add replicas; sufficiently lower usage can eventually remove them, subject to HPA algorithm details and scale-down stabilization. |

A simplified version of the HPA calculation is:

```text
desired replicas = ceiling(current replicas × current average utilization / target utilization)
```

For example, two pods averaging 120% of their CPU requests would produce `ceiling(2 × 120 / 80) = 3` desired replicas, before applying minimum/maximum limits and autoscaler stabilization behavior.

---

## 8. `manifests/pdb.yaml`

[View the original generated PDB file at commit `0e04180`](https://github.com/VibsWorld/HelloWorldApp/blob/0e04180e482e30898a6f1c253a48c9c4b251517b/manifests/pdb.yaml)

The original file used `app: hello-world-deploy` on line 13. The table below reflects the corrected selector; the other lines are unchanged.

A PodDisruptionBudget (PDB) limits how many **matching** pods may be voluntarily disrupted at once, for example during a controlled node drain. It is not a backup, does not prevent all crashes or involuntary node failures, and does not create replicas by itself.

| Line | Source | Explanation |
|---:|---|---|
| 1 | `apiVersion: policy/v1` | Uses the `policy/v1` API group that contains PodDisruptionBudgets. |
| 2 | `kind: PodDisruptionBudget` | Declares a PDB object. |
| 3 | `metadata:` | Starts the PDB's identity and metadata. |
| 4 | `name: hello-world-deploy` | Names the PDB. Sharing the workload's name is allowed because PDB and Deployment are different resource kinds. |
| 5 | `labels:` | Starts labels attached to the PDB object. |
| 6 | `app.kubernetes.io/name: hello-world-deploy` | Labels the PDB itself with the application name. This is not the pod selector used to apply the budget. |
| 7 | `app.kubernetes.io/part-of: hello-world-deploy-project` | Groups the PDB under the logical project name for organization. |
| 8 | `kubernetes.azure.com/generator: devhub` | Records Azure Dev Hub as the generator. |
| 9 | `spec:` | Starts disruption limits and pod selection. Like the HPA, this file has no explicit `metadata.namespace`, so the workflow supplies it; manual application must target the intended namespace. |
| 10 | `maxUnavailable: 1` | Allows at most one selected pod to be unavailable during eligible voluntary disruptions. It is an absolute pod count, not a percentage. Whether an eviction is allowed also depends on the current/expected healthy pod count. |
| 11 | `selector:` | Starts the rule that determines which pods this PDB protects. |
| 12 | `matchLabels:` | Requires exact label matches. |
| 13 | `app.kubernetes.io/name: hello-world-deploy` | Matches the Deployment's pod-template label exactly. The PDB therefore applies to the application pods and can restrict their eligible voluntary disruptions according to `maxUnavailable`. This corrected key replaces the original generated selector, `app: hello-world-deploy`, which matched none of these pods. |

The selector match can be verified after deployment with commands such as:

```bash
kubectl get pods -n hello-world-test-ns --show-labels
kubectl get poddisruptionbudget hello-world-deploy -n hello-world-test-ns -o yaml
```

The important comparison is between the **pod template labels**, not the PDB's own metadata labels, and the PDB's `spec.selector.matchLabels`.

---

## 9. How the files connect

### Names and selectors

| Relationship | How it is connected |
|---|---|
| Deployment to pods | `spec.selector.matchLabels` matches `spec.template.metadata.labels` using `app.kubernetes.io/name: hello-world-deploy` |
| Service to pods | Service `spec.selector` uses that same pod label and forwards only to ready endpoints |
| HPA to Deployment | `scaleTargetRef` selects API `apps/v1`, kind `Deployment`, name `hello-world-deploy` |
| Deployment to ConfigMap | `envFrom.configMapRef.name` selects `hello-world-deploy-config` |
| Deployment to Secret | `envFrom.secretRef.name` optionally selects `secret-ref` |
| Anti-affinity/spread to pods | Their label selectors count/avoid pods with `app.kubernetes.io/name: hello-world-deploy` |
| PDB to pods | The corrected `spec.selector.matchLabels` uses the same `app.kubernetes.io/name: hello-world-deploy` pod label as the Deployment template |

### Image flow

The manifest contains:

```text
testaksclusterregistry.azurecr.io/hello-world-app-image:latest
```

The workflow builds and then supplies:

```text
testaksclusterregistry.azurecr.io/hello-world-app-image:<full-git-commit-SHA>
```

That commit-SHA value comes from `github.sha`. This gives a direct audit trail from a running image tag back to a source commit. ACR stores the image; AKS pulls it through the cluster's registry integration; the Deployment runs it; the Service exposes the resulting ready pods.

### Port flow

```text
Client
  → Azure load balancer / external IP, port 80
  → Kubernetes Service port 80
  → selected ready pod, targetPort 80
  → ASP.NET Core container listening on port 80
```

No Ingress controller or TLS certificate is configured by these files. The current entry point is the `LoadBalancer` Service over plain HTTP.

## 10. Useful verification commands

These commands assume `kubectl` is already authenticated to the intended cluster. For a private cluster, the workflow's `az aks command invoke` pattern may be needed instead.

```bash
# Show the main resources in the application namespace.
kubectl get deployments,pods,services,hpa,pdb -n hello-world-test-ns -o wide

# Show pod labels and node placement.
kubectl get pods -n hello-world-test-ns --show-labels -o wide

# See the Service's external IP and ports.
kubectl get service hello-world-deploy -n hello-world-test-ns

# Inspect the exact deployed image tag and resource settings.
kubectl get deployment hello-world-deploy -n hello-world-test-ns -o yaml

# Inspect recent events, including probe, scheduling, image-pull, and scaling messages.
kubectl get events -n hello-world-test-ns --sort-by=.lastTimestamp

# Describe resources for more detailed status and events.
kubectl describe deployment hello-world-deploy -n hello-world-test-ns
kubectl describe hpa hello-world-deploy -n hello-world-test-ns
kubectl describe pdb hello-world-deploy -n hello-world-test-ns
```

For the public Service address, wait until `EXTERNAL-IP` changes from `<pending>` to an actual address, then test:

```bash
curl --verbose http://<external-IP>/
```

If applying the manifests manually rather than through the workflow, create/select the namespace deliberately and ensure the HPA/PDB land there:

```bash
kubectl create namespace hello-world-test-ns
kubectl apply -f ./manifests -n hello-world-test-ns
```

The namespace option is important for the HPA and PDB because their manifests do not explicitly set `metadata.namespace`. Also note that manual use of the Deployment file without the workflow's image override uses the manifest's `:latest` tag.

## 11. Official references

- [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [Azure/login action](https://github.com/Azure/login)
- [Azure ACR build](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tutorial-quick-task)
- [Azure/k8s-deploy action](https://github.com/Azure/k8s-deploy)
- [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Kubernetes resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Pod disruption budgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets)
- [Pod topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Linux capabilities](https://man7.org/linux/man-pages/man7/capabilities.7.html)

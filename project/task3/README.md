# Task 3 – GitHub Actions CI/CD

Workflow: [`.github/workflows/cicd.yml`](../../.github/workflows/cicd.yml). It sits at the repo root because GitHub only runs workflows from there.

## Pipeline
```
Release published on GitHub
   │
   ├─ Job 1: build-and-push   (ubuntu-latest, matrix: backend, frontend)
   │     checkout → buildx → docker login → build project/task1/<service>
   │     → push <user>/cms-<service>:<release-tag> and :latest
   │
   └─ Job 2: deploy           (self-hosted runner on the Fedora VM)
         kubectl set image deployment/backend and deployment/frontend to the new tag
         → kubectl rollout status → kubectl get pods
```
Each deployment points at the exact release tag, so Kubernetes always pulls the new image, and every deploy appears in `kubectl rollout history`.

**Why a self-hosted runner?** The cluster runs inside a local VM, so GitHub's cloud runners cannot reach its API server. A runner installed on the VM pulls jobs from GitHub over outbound HTTPS and runs `kubectl` locally. No ports need to be opened.

## Setup

### 1. Repository secrets
In **Settings → Secrets and variables → Actions**, add:
| Name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | your Docker Hub username |
| `DOCKERHUB_TOKEN` | a Docker Hub access token (Account settings → Personal access tokens, Read & Write) |

### 2. Self-hosted runner on the Fedora VM
In **Settings → Actions → Runners → New self-hosted runner → Linux x64**, GitHub shows the commands with your token. They look like this:
```bash
mkdir ~/actions-runner && cd ~/actions-runner
curl -o runner.tar.gz -L https://github.com/actions/runner/releases/download/v<ver>/actions-runner-linux-x64-<ver>.tar.gz
tar xzf runner.tar.gz
./config.sh --url https://github.com/<you>/devops --token <TOKEN>
sudo ./svc.sh install $USER && sudo ./svc.sh start
```
The runner service runs as your user, so it uses your `~/.kube/config` and can run `kubectl`. Check that with `kubectl get nodes` as that user.
> If a SELinux denial stops the service from starting, run `sudo chcon -R -t bin_t ~/actions-runner` and start it again.

### 3. Trigger it
```bash
git tag v1.1 && git push origin v1.1
```
Then go to **GitHub → Releases → Draft a new release**, choose tag `v1.1`, and click **Publish**. You can also create the release with the CLI: `gh release create v1.1 --notes "test"`.

Check the result:
```bash
kubectl -n cms get deploy -o wide        # IMAGES column shows :v1.1
kubectl -n cms rollout history deployment/backend
```
📸 Screenshots: the Actions run with both jobs green, the Docker Hub tags list, the runner shown as "Idle", and the `kubectl` output with the new tag.

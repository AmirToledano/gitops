# gitops - what runs in the cluster

This repo is the **single source of truth** for what is deployed. Nobody runs
`kubectl apply` or `helm install` for the apps: CI writes to this repo, and
ArgoCD (inside the cluster) makes the cluster match it.

Part of the course final project:

| Repo | What's in it |
|---|---|
| [docker-pj](https://github.com/AmirToledano/docker-pj) | App, Dockerfile, Jenkinsfile, Helm chart |
| **gitops** (this repo) | Rendered manifests per department/environment + the ApplicationSet |
| [terraform-builder](https://github.com/AmirToledano/terraform-builder) | EC2 `builder` server on AWS: Docker + the app, installed and checked automatically |

## Structure

```
ApplicationSet/
  systems-manifests.yaml     The project's ApplicationSet (applied once with kubectl)
systems/
  <department>/              = Kubernetes namespace (hr, finance, legal, digital)
    <env>/                   dev / qa / prd
      <app>.yaml             Output of `helm template`, written by Jenkins. One file per app.
```

The project app today:

```
systems/finance/dev/docker-pj.yaml   -> ArgoCD Application "finance-dev-docker-pj", namespace "finance"
systems/finance/qa/docker-pj.yaml    -> created when someone promotes to qa (see below)
systems/finance/prd/docker-pj.yaml   -> created when someone promotes to prd
```

**Why this order (department -> env -> app):** opening a department's folder
shows all of its apps per environment, and every app has its own file named
after it, so apps in the same folder never overwrite each other.

**Why rendered YAML and not a chart + values:** the file in Git is exactly what
runs. A reviewer sees the real Deployment/Service/Ingress diff in every commit,
and ArgoCD does not need to know about Helm.

## How a change gets deployed

1. A developer pushes code to `docker-pj`.
2. Jenkins builds, scans and pushes the image `amirtoledano/docker-pj:<version>`.
3. Jenkins runs `helm template ... -f values-<env>.yaml --set image.tag=<version>`
   and commits the output to `systems/finance/<env>/docker-pj.yaml`.
4. The ApplicationSet's **Git files generator** finds the file and creates/updates the
   Application. With `automated` sync, ArgoCD applies the change: a rolling update
   to the new image.

### The ApplicationSet (`ApplicationSet/systems-manifests.yaml`)

- **Generator:** Git *files* on `systems/*/dev/*.yaml`. One file = one Application.
- **Name:** `<department>-<env>-<app>`, from the path segments, e.g. `finance-dev-docker-pj`.
- **Source:** the file's folder, with `directory.include` = only that file.
- **Destination namespace:** the department (`CreateNamespace=true`).
- **Sync:** `automated` + `prune` (removed from Git -> removed from the cluster) +
  `selfHeal` (manual changes in the cluster are reverted to Git).

## Environments

| | dev | qa | prd |
|---|---|---|---|
| Replicas | 1 | 2 | 3 |
| Ingress host | `dev.docker-pj.local` | `qa.docker-pj.local` | `prd.docker-pj.local` |
| Message | DEV | QA | PRD |
| Updated by | every commit, automatically | a person: Jenkins *Build with Parameters*, `ENV=qa` | a person: `ENV=prd` |
| Deployed in this lab | yes | no (file only) | no (file only) |

The values come from `helmchart/values-<env>.yaml` in the docker-pj repo.

**Why only dev is deployed:** the lab has one cluster, and the namespace is the
department. qa and prd of the same app would land in the same namespace with the
same names and overwrite dev. With a cluster per environment, the generator path
becomes `systems/*/*/*.yaml` and the destination is chosen by the env segment.

## Install / update

One time, after ArgoCD is installed:

```bash
kubectl apply -n argocd -f ApplicationSet/systems-manifests.yaml
```

From then on nothing is applied by hand. To deploy a new version: push to docker-pj
(dev), or run the Jenkins job with `ENV=qa` / `ENV=prd`.

Check:

```bash
kubectl get applications -n argocd
kubectl get pods -n finance
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80 &
curl -H "Host: dev.docker-pj.local" http://localhost:8080
```

Rollback: `git revert` the deploy commit in this repo; ArgoCD syncs back to the previous version.

## ArgoCD labs (course exercises, kept on purpose)

| Path | What it shows |
|---|---|
| `configuration/project.yaml` | Own AppProject `my-project`: allowed repos and destinations |
| `applications/app1-application.yaml`, `app2-application.yaml` + `apps/` | Application from plain manifests in this repo |
| `applications/podinfo-application.yaml` | Application from an external Helm chart (podinfo 6.15.0) |
| `applicationsets/example-applicationset.yaml` | ApplicationSet with a **list** generator (team-a dev/qa/prd/stage, branch `example-1-appset`) |
| `applicationsets/systems-dynamic.yaml` | ApplicationSet with a **Git directories** generator (branch `example-2-dynamic-generator`) |

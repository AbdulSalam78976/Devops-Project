# DevOps Project – Complaint Management System (CMS)

Final year project: **Complaint Management System**
- **Frontend:** Flutter (built for web, served by nginx)
- **Backend:** Node.js / Express REST API
- **Database:** MongoDB

| Folder | Task |
|---|---|
| [project/task1](project/task1) | Dockerize the full app (frontend, backend, database) |
| [project/task2](project/task2) | Push images to Docker Hub, deploy to single-node Kubernetes, NGINX Ingress, Kube-Eagle monitoring with Helm |
| [project/task3](project/task3) | GitHub Actions CI/CD: build and push a new image on every release, then auto-deploy to the cluster |

The workflow file sits at [.github/workflows/cicd.yml](.github/workflows/cicd.yml), because GitHub only runs workflows from that path.

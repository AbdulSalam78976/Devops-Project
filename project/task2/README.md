# Task 2 – Docker Hub, Kubernetes Deployment, NGINX Ingress, Kube-Eagle Monitoring

Run everything on the **Fedora VM** that has the single-node cluster from assignment 4.
The commands assume **minikube**. If you used kubeadm or k3s instead, see the notes in each step.

Files:
- `k8s/app.yaml`: Namespace `cms`, plus a Deployment and Service each for mongo, backend and frontend, plus the Ingress
- `monitoring-values.yaml`: kube-prometheus-stack values that make Prometheus scrape Kube-Eagle

---

## 1. Upload images to Docker Hub
```bash
docker login                                    # use a Docker Hub access token as the password
export U=<your-dockerhub-username>
cd devops/project/task1
docker build -t $U/cms-backend:v1  -t $U/cms-backend:latest  ./backend
docker build -t $U/cms-frontend:v1 -t $U/cms-frontend:latest ./frontend
docker push --all-tags $U/cms-backend
docker push --all-tags $U/cms-frontend
```
📸 Screenshot: the Docker Hub page showing both repositories.

## 2. Deploy to Kubernetes
```bash
minikube start --driver=docker        # skip if the cluster is already running
kubectl get nodes

cd ../task2
sed -i "s/DOCKERHUB_USER/$U/g" k8s/app.yaml

kubectl apply -f k8s/app.yaml          # creates the namespace first
kubectl -n cms create secret generic cms-secrets --from-env-file=../task1/.env
kubectl -n cms rollout restart deployment/backend   # pick up the secret
kubectl -n cms get all
```
- MongoDB stores its data on the node through `hostPath` (`/data/cms-mongo`). This works on a single node without a StorageClass.
- The backend gets `MONGODB_URI=mongodb://mongo:27017/cms` and reads the rest of its config from the `cms-secrets` Secret.

📸 Screenshot: `kubectl -n cms get all`

## 3. Expose the app with NGINX Ingress
```bash
minikube addons enable ingress
# kubeadm/k3s alternative:
# kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
kubectl -n ingress-nginx get pods
kubectl -n cms get ingress

echo "$(minikube ip) cms.local" | sudo tee -a /etc/hosts
curl -I http://cms.local
```
Open **http://cms.local** in Firefox on the VM.
Routing: `/api` goes to `backend:4000`, and everything else goes to `frontend:80`.

📸 Screenshots: `kubectl -n cms get ingress`, and the app open at cms.local.

## 4. Monitoring with the Kube-Eagle Helm chart
Kube-Eagle exports CPU and memory requests, limits and usage for each node and pod as Prometheus metrics. It needs **metrics-server**.

```bash
# Helm
sudo dnf -y install helm
minikube addons enable metrics-server

# Kube-Eagle
helm repo add kube-eagle https://raw.githubusercontent.com/cloudworkz/kube-eagle-helm-chart/master
helm repo update
helm install kube-eagle kube-eagle/kube-eagle -n monitoring --create-namespace
kubectl -n monitoring get pods,svc

# Prometheus + Grafana to collect and display the metrics
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring -f monitoring-values.yaml
```
> If `kubectl -n monitoring get svc` shows the Kube-Eagle service under a different name, fix the target in `monitoring-values.yaml` and run `helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring -f monitoring-values.yaml`.

Check it:
```bash
kubectl -n monitoring port-forward svc/kube-eagle 8080:8080 &
curl -s localhost:8080/metrics | grep eagle_ | head

kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80 &
```
Open **http://localhost:3000** and log in as `admin` / `admin123`. Go to **Dashboards → New → Import**, enter ID **9871** (the Kube-Eagle dashboard), and pick Prometheus as the data source.

📸 Screenshots: `helm list -n monitoring`, the `/metrics` output, and the Grafana Kube-Eagle dashboard.

**Host-Nodename Kubernetes Demo**

This project demonstrates running the `node-hostname` Node.js application inside a Kubernetes cluster using Docker and kind. The app returns its hostname and version, which allows verification of rolling updates, scaling, and load balancing.

- Docker containerization of Node.js app
- Kubernetes Deployment & Service
- Rolling updates
- Multiple replicas with load balancing
- Local development using `kind`
- Port-forwarding to access the service locally

**What I Did**

Cloned the app repository
Checked the app version in package.json

Built Docker image
bash
docker build --no-cache -t node-hostname:2.0 .

Used below commands

kind load docker-image node-hostname:2.0 --name node-hostname

kubectl get pods

kubectl describe deployment node-hostname

kubectl port-forward svc/node-hostname 8080:80

http://localhost:8080


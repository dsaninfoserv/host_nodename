**Node-Hostname Kubernetes Demo**

This project demonstrates running the node-hostname Node.js application inside a Kubernetes cluster using Docker and kind. The app returns its hostname and version, which allows verification of rolling updates, scaling, and load balancing.

---

**What I Did**

1. **Cloned the app repository**  
    - git clone https://github.com/cristiklein/node-hostname.git
    cd node-hostname

   - Checked the app version in `package.json`

2. **Built Docker image**
    bash
    docker build --no-cache -t node-hostname:2.0 .
    docker run -p 3000:3000 node-hostname:2.0



3. **Loaded image into kind cluster**
    - kind load docker-image node-hostname:2.0 --name node-hostname

4 **kind installation**

brew install kind

5 **I used below command to create cluster**

kind create cluster --name node-hostname

**kubectl get nodes**
NAME                          STATUS   ROLES           AGE    VERSION
node-hostname-control-plane   Ready    control-plane   133m   v1.35.0
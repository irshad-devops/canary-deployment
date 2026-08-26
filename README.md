#  Kubernetes Canary Deployment

A hands-on Kubernetes practical demonstrating a **basic Canary Deployment strategy** using Kubernetes Deployments, Pods, Labels, Selectors, and a ClusterIP Service.

The practical was performed on a **Kind Kubernetes cluster** and tested using `kubectl` and `curl`.

---

##   What is Canary Deployment?

A **Canary Deployment** is a deployment strategy where a new version of an application is released alongside the stable production version.

Instead of immediately replacing the production version, a small amount of traffic can reach the new version while the stable version continues serving users.

### Basic Architecture

```text
                         Client
                           |
                           v
                  +------------------+
                  | ClusterIP Service|
                  | canary-test-svc  |
                  +--------+---------+
                           |
                    selector:
                  app=canary-test
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
        Main Pod      Main Pod      Main Pod
          v1.0          v1.0          v1.0
             \             |             /
              \            |            /
               +-----------+-----------+
                           |
                           v
                     Canary Pod
                         v2.0
```

---

##   Technologies Used

* Kubernetes
* Kind
* Docker
* kubectl
* NGINX
* YAML
* Linux/Bash

---

##  Project Structure

```text
07-canary/
│
├── README.md
├── main-deployment.yaml
├── canary-deployment.yaml
└── canary-service.yaml
```

---

#  Create the Main Deployment

The main Deployment represents the stable production version.

It uses **3 replicas**.

Apply the Deployment:

```bash
kubectl apply -f main-deployment.yaml
```

Verify:

```bash
kubectl get deployments
```

Expected:

```text
NAME              READY   UP-TO-DATE   AVAILABLE
main-deployment   3/3     3            3
```

Check the Pods:

```bash
kubectl get pods --show-labels
```

---

#  Create the ClusterIP Service

The Service exposes the application internally inside the Kubernetes cluster.


Apply:

```bash
kubectl apply -f canary-service.yaml
```

Check:

```bash
kubectl get svc
```

Example:

```text
NAME              TYPE        CLUSTER-IP
canary-test-svc   ClusterIP   10.96.x.x
```

---

# 3️⃣ Test the Main Application

Enter a Kind worker node:

```bash
docker exec -it developer-worker2 bash
```

Find the Service IP:

```bash
kubectl get svc
```

Then test the Service:

```bash
curl <SERVICE-IP>
```

Example:

```bash
curl 10.96.249.93
```

Expected response:

```text
I'm the main production environment!
```

---

# 4️⃣ Create the Canary Deployment

Now deploy the new application version.

The Canary Deployment uses **1 replica**.


Apply:

```bash
kubectl apply -f canary-deployment.yaml
```

Verify:

```bash
kubectl get deployments
```

Expected:

```text
NAME                READY
canary-deployment   1/1
main-deployment     3/3
```

---

#  Verify Pod Labels

Run:

```bash
kubectl get pods --show-labels
```

The main Pods should have:

```text
app=canary-test
environment=main
```

The Canary Pod should have:

```text
app=canary-test
environment=canary
```

The important common label is:

```text
app=canary-test
```

Because the Service selects:

```yaml
selector:
  app: canary-test
```

the Service can discover **both Main and Canary Pods**.

---

#  Verify Service Endpoints

Check the Service endpoints:

```bash
kubectl get endpoints canary-test-svc
```

On newer Kubernetes versions, EndpointSlices are preferred:

```bash
kubectl get endpointslice \
  -l kubernetes.io/service-name=canary-test-svc
```

The Service should have four endpoints:

```text
3 Main Pod endpoints
+
1 Canary Pod endpoint
```

Conceptually:

```text
Service
   |
   +-- Main Pod
   +-- Main Pod
   +-- Main Pod
   +-- Canary Pod
```

---

#  Test Canary Traffic

From the Kind worker node:

```bash
curl <SERVICE-IP>
```

Run multiple requests:

```bash
for i in {1..20}; do
  curl -s <SERVICE-IP>
  echo
done
```

You may see responses such as:

```text
I'm the main production environment!
I'm the main production environment!
I'm the canary!
I'm the main production environment!
I'm the main production environment!
I'm the canary!
```

This demonstrates that the Service is sending requests to Pods belonging to both Deployments.

### ⚠️ Important

This basic configuration should **not** be described as an exact 75/25 traffic split.

There are:

```text
3 Main Pods
1 Canary Pod
```

so the Canary represents one of four available endpoints, but Kubernetes Service load balancing does not provide a guaranteed request-by-request percentage.

For precise traffic percentages, production environments commonly use technologies such as:

* Ingress controllers
* Service meshes
* Argo Rollouts
* Other progressive delivery solutions

---

#  Route Traffic Only to Canary

The Service can be changed from:

```yaml
selector:
  app: canary-test
```

to:

```yaml
selector:
  app: canary-test
  environment: canary
```

Now only the Canary Pod matches the Service selector.

Check the Service:

```bash
kubectl describe svc canary-test-svc
```

Then test:

```bash
curl <SERVICE-IP>
```

Expected:

```text
I'm the canary!
```

Repeated requests should now target the Canary endpoint while it exists and is ready.

---

# 9️⃣ Canary Rollback

If the Canary version has a problem, remove the Canary Deployment:

```bash
kubectl delete deployment canary-deployment
```

Verify:

```bash
kubectl get deployments
```

The stable Deployment remains:

```text
main-deployment   3/3
```

The Canary Deployment is removed.

Verify the Service endpoints:

```bash
kubectl get endpointslice \
  -l kubernetes.io/service-name=canary-test-svc
```

The Canary endpoint should disappear.

The stable Main Pods remain available.

---

#  Canary Deployment Workflow

```text
        Stable Version
              |
              v
       Main Deployment
          3 replicas
              |
              v
         ClusterIP
          Service
              |
              v
       Deploy Canary
          1 replica
              |
              v
       Test New Version
              |
        +-----+-----+
        |           |
      Good         Bad
        |           |
        v           v
   Continue       Rollback
   rollout        Canary
        |           |
        +-----+-----+
              |
              v
       Stable Production
```

---

#  Key Kubernetes Concepts Learned

### Deployments

Used separate Deployments for:

```text
Main
Canary
```

### Pods

The Main Deployment runs:

```text
3 Pods
```

The Canary Deployment runs:

```text
1 Pod
```

### Labels

Main:

```yaml
app: canary-test
environment: main
```

Canary:

```yaml
app: canary-test
environment: canary
```

### Service Selector

The shared Service initially uses:

```yaml
selector:
  app: canary-test
```

This allows it to discover both versions.

### Endpoints

The Service maintains endpoints for the ready Pods matching its selector.

### Rollback

Removing the Canary Deployment removes its Pods from the Service's available endpoints.

---

#  Useful Commands

```bash
kubectl get pods
```

```bash
kubectl get pods --show-labels
```

```bash
kubectl get deployments
```

```bash
kubectl get svc
```

```bash
kubectl describe svc canary-test-svc
```

```bash
kubectl get endpoints canary-test-svc
```

```bash
kubectl get endpointslice \
  -l kubernetes.io/service-name=canary-test-svc
```

```bash
kubectl get pods -o wide
```

```bash
kubectl delete deployment canary-deployment
```

---

#  Learning Outcome

Through this practical, I gained hands-on experience with:

* Kubernetes Canary Deployment
* Multiple Deployments
* Kubernetes Labels
* Service Selectors
* ClusterIP Services
* Pod discovery
* Service endpoints
* Canary traffic testing
* Canary-only routing
* Canary rollback
* Kind Kubernetes clusters
* `kubectl` troubleshooting

---

##  Conclusion

This practical demonstrates how a basic Kubernetes Service can expose multiple application versions simultaneously by using common labels and selectors.

The stable application continues running while a new Canary version is introduced for testing. After validation, the Canary can either be promoted further or removed through rollback.

This is a foundational Kubernetes deployment pattern and provides a practical understanding of how **Services, Labels, Selectors, Deployments, Pods, and Endpoints** work together.

---

## 👨‍💻 Author

**Irshad Ullah**

DevOps & Cloud Engineer

Focus Areas:

```text
Kubernetes | Docker | Linux | Terraform | CI/CD | Cloud | DevOps
```


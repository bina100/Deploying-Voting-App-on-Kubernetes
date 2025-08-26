# Deploying-Voting-App-on-Kubernetes
Steps to Deploy

Run the following commands in PowerShell (or terminal with kubectl configured):

Apply Kubernetes manifests

```kubectl apply -f .```


This will create all the resources (pods, deployments, services).

Verify Pods are running

```kubectl get pod```


Check Services

```kubectl get svc```


This shows the exposed services and their ports.

Get Node details (optional)

```kubectl get node -o wide```


Access the Voting App

```minikube service vote```


This will open the voting app in your default browser.

Access the Result App

```minikube service result```


This will open the result app in your default browser.

✅ Now your voting app and result app should be running on Kubernetes with Minikube!


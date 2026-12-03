# Secure Cloud-Native Language Detection

We developed this application as a group project for the Secure Cloud Computing course (2025/2026) in the MSc in Computer Engineering at the University of Salerno.

The application identifies the language of a text entered by the user. We used the inference workload to study how a containerized application can be deployed, secured and scaled in Kubernetes, and to evaluate its performance under different resource and traffic configurations.

## Architecture

```mermaid
flowchart LR
    U[Client] -->|HTTPS| I[NGINX Ingress]
    I --> F[Frontend Service / FastAPI + Jinja2]
    F -->|HTTP / predict| B[Backend Service / FastAPI]
    B --> M[Read-only local model volume]
    H[Horizontal Pod Autoscalers] -.-> F
    H -.-> B
    S[Metrics Server] -.-> H
```

The application consists of two FastAPI services with separate Docker images and scaling policies. The frontend uses Jinja2 to render the web interface, sends prediction requests to the backend and maps the returned language codes to readable names, grouping dialects where appropriate.

The backend loads a scikit-learn model at startup from a read-only volume and exposes the `/predict` endpoint. We used Kind to run Kubernetes locally and the Metrics Server to supply resource metrics to the Horizontal Pod Autoscalers.

## Security

During the course project, we used Bandit to analyse the Python source code and Docker Scout to inspect the container images for known vulnerabilities. The frontend now sets a timeout of 30 seconds on requests to the backend.

The final configuration includes the following measures:

- Python 3.12 slim base images and a pip upgrade during the image build.
- Non-root containers (UID 1000), with privilege escalation disabled and all Linux capabilities dropped through the Kubernetes security context.
- A frontend listening on port 8080, with both Kubernetes services exposing port 80 internally. The final configuration uses ClusterIP services; the NodePort variant is kept for the earlier benchmarks.
- TLS termination, per-client rate limiting and a request-body size limit at the NGINX ingress.
- A read-only mount for the model, with CPU and memory requests and limits defined for both services.

These controls were tested in the context of the course project. The dependencies are not fully pinned, and the original vulnerability scans do not establish the security of images built today.

## Experimental results

The following results come from the course report.

| Metric | Reported result |
| --- | --- |
| Language classifier | 90.91% accuracy on the independent WiLi-2018 test split |
| Static infrastructure benchmark | Up to 5,510.59 requests/s (not ML inference throughput) |
| AWS EKS capacity and cost planning | Estimated 71.8% reduction versus static compute provisioning under the report's assumptions |

We ran the application and the benchmarks on local Kind clusters. The AWS EKS analysis was a capacity and cost estimate; we did not deploy the application on AWS. The measured throughput refers to the original hardware, workload and cluster configuration. No new benchmarks have been run since the course evaluation.

## Language detection model

The classifier uses character-level TF-IDF (unigrams and bigrams) with Multinomial Naive Bayes, trained on the WiLi-2018 dataset of 235 languages. The training procedure and evaluation are described in the course report.

The serialized model is about 1.17 GB. It is included in the original submission archive but omitted from this repository because of its size. A training script and a public download of the model are not available here.

If you have the original model, place it in:

```text
language_detection_app/models/language_detector_CPU_NB_full_ngrams1-2.joblib
```

Use a trusted copy of the artifact and a scikit-learn version compatible with the training environment. Loading an untrusted joblib file can execute arbitrary code. If the model is missing or fails to load, the backend starts but prediction requests return HTTP 503. The TCP readiness probe does not check whether the model loaded successfully.

## Running locally

You will need Docker, Kind, kubectl, OpenSSL, a compatible Metrics Server and an ingress controller that supports the NGINX annotations used in the manifests.

From the repository root:

```bash
cd language_detection_app
mkdir -p models
cp kind-cluster-config.yaml kind-local.yaml
```

Copy the model into the models directory and replace every `/ABSOLUTE/PATH/TO/models` in kind-local.yaml with the absolute path on your machine. On Windows, the path must be accessible to Docker Desktop. The alternative two- and three-worker configurations are available for the NodePort benchmarks.

```bash
docker build -t language-backend:v2 ./backend
docker build -t language-frontend:v2 ./frontend
kind create cluster --config kind-local.yaml --name language-cluster
kind load docker-image language-backend:v2 --name language-cluster
kind load docker-image language-frontend:v2 --name language-cluster
kubectl config use-context kind-language-cluster
```

Install compatible versions of the ingress controller and Metrics Server in the cluster. We used ingress-nginx and disabled kubelet certificate verification for Metrics Server in the original local lab. Use trusted kubelet certificates wherever possible. The historical ingress configuration is intended for reproducing the lab, not for new production deployments.

Generate a local certificate and create the corresponding Kubernetes TLS secret:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout tls.key -out tls.crt -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost"
kubectl create secret tls language-tls --key tls.key --cert tls.crt
kubectl apply -f k8s-services.yaml
kubectl apply -f k8s-backend-deployment.yaml
kubectl apply -f k8s-frontend-deployment.yaml
kubectl apply -f k8s-hpa-frontend.yaml
kubectl apply -f k8s-hpa-backend.yaml
kubectl apply -f k8s-ingress.yaml
kubectl get pods,svc,hpa,ingress
kubectl port-forward --address 127.0.0.1 -n ingress-nginx deployment/ingress-nginx-controller 9443:443
```

Open https://localhost:9443. The certificate is self-signed, so you will need to trust it explicitly for local testing. Apply only one of the service configurations at a time. To remove the cluster, run `kind delete cluster --name language-cluster`.

## Repository layout

```text
language_detection_app/
  backend/                    Inference API and Dockerfile
  frontend/                   Web interface and Dockerfile
  k8s-*-deployment.yaml       Workloads and security contexts
  k8s-hpa-*.yaml              Autoscaling policies
  k8s-services*.yaml          Final and baseline service configurations
  k8s-ingress.yaml            TLS and ingress limits
  kind-cluster-*.yaml         Local cluster templates
  benchmarker.yaml            Benchmarking pod
```

## Project scope and limitations

This repository contains the code and configuration from the group coursework, with local artifacts removed. The model, TLS private key, generated certificate and Python caches are excluded. The model is mounted from the host in the Kind setup; a production deployment would need a different approach to artifact distribution and storage, pinned dependencies, model-aware readiness checks and further security testing.

The full course report contains the experimental methodology and results. It is not included here because it contains student identifiers.

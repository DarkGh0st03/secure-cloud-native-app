# Secure Cloud-Native Language Detection

A containerized language identification application developed as a team-based academic project for Secure Cloud Computing (2025/2026), MSc in Computer Engineering, University of Salerno.

The project focuses on cloud infrastructure, security hardening, orchestration, autoscaling and performance evaluation. The language classifier supplies a realistic CPU-intensive workload; it is not the primary research contribution.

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

Frontend and inference backend are independently containerized and scaled. The frontend performs language-code mapping and dialect aggregation. The backend loads a serialized scikit-learn pipeline once at startup and exposes a prediction endpoint.

## Security engineering

- Source-code analysis with Bandit; the frontend HTTP client includes a request timeout.
- Container vulnerability assessment with Docker Scout during the academic evaluation.
- Python 3.12 slim base images and pip upgrade, non-root execution (UID 1000), and Kubernetes security contexts that disable privilege escalation and drop all Linux capabilities.
- Frontend container listens on port 8080; internal services expose port 80.
- ClusterIP services in the final configuration; separate NodePort manifests are retained for baseline experiments only.
- TLS termination, per-client request throttling and request-body limits at the ingress.
- Read-only model mount. Resource requests, limits and horizontal autoscaling are defined in the manifests.

These measures are educational controls, not a claim of complete production security. Dependency versions are not fully locked; historical vulnerability scans are not current assurance.

## Results reported in the academic evaluation

| Metric | Reported result |
| --- | --- |
| Language classifier | 90.91% accuracy on the independent WiLi-2018 test split |
| Static infrastructure benchmark | Up to 5,510.59 requests/s (not ML inference throughput) |
| AWS EKS capacity and cost planning | Estimated 71.8% reduction versus static compute provisioning under the report's assumptions |

The deployment and benchmarking were performed locally using Kind. AWS EKS was evaluated as a capacity-planning scenario, not as a deployed production environment. Results depend on the hardware, workload and configuration. No new benchmark was performed for this portfolio cleanup.

## Model artifact

The original character-level TF-IDF (1–2 grams) and Multinomial Naive Bayes pipeline was trained on WiLi-2018 (235 languages). The serialized model is approximately 1.17 GB and is intentionally not committed to Git. The original course report documents training and evaluation. The archive used for the submission contains the artifact; this repository does not include a training script or provide a public model download.

To run inference, obtain the trusted original artifact separately and place it at:

```text
language_detection_app/models/language_detector_CPU_NB_full_ngrams1-2.joblib
```

Only load a trusted artifact: joblib deserialization can execute code. Use a scikit-learn environment compatible with the original training version. Without the artifact, the backend can start but returns HTTP 503 for predictions; the current TCP readiness probe does not validate successful model loading.

## Local setup

Requirements: Docker, Kind, kubectl, OpenSSL, a compatible Metrics Server, and an ingress controller compatible with the academic NGINX annotations. This is a local lab, not a production deployment guide.

From the repository root:

```bash
cd language_detection_app
mkdir -p models
cp kind-cluster-config.yaml kind-local.yaml
```

Place the model in the models directory and replace every `/ABSOLUTE/PATH/TO/models` in kind-local.yaml with its absolute host path (for Windows Docker Desktop, use an accessible shared path). The alternative two- and three-worker configurations support the original NodePort benchmarking experiments.

```bash
docker build -t language-backend:v2 ./backend
docker build -t language-frontend:v2 ./frontend
kind create cluster --config kind-local.yaml --name language-cluster
kind load docker-image language-backend:v2 --name language-cluster
kind load docker-image language-frontend:v2 --name language-cluster
kubectl config use-context kind-language-cluster
```

Install compatible versions of the ingress controller and Metrics Server in this local cluster. The original report used ingress-nginx and a lab-only Metrics Server kubelet TLS verification bypass; use a trusted kubelet certificate configuration wherever possible. The historical controller configuration is not a recommendation for new production deployments.

Generate your own local TLS certificate instead of using a committed private key:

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

Open https://localhost:9443. The self-signed certificate must be explicitly trusted for the local lab. Do not apply both service variants at the same time. To remove the lab, run `kind delete cluster --name language-cluster`.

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

## Limitations and provenance

This is a cleaned public snapshot of the original group coursework, not a production service. The model, private TLS key, generated certificate and Python caches are excluded. The model is mounted from the host for the local Kind experiment; a production design would require a different artifact distribution and storage strategy, verified dependency pinning, model-aware readiness checks and further security validation. See the academic report for detailed methodology; no report containing student identifiers is published here.

# Argo Backend Project

This repository contains the configuration and resources for deploying backend services using Argo CD, Helm, and Kubernetes manifests.

## Project Structure

- `app-of-apps.yaml`: Argo CD App of Apps manifest for managing multiple applications.
- `applications/`: Contains Argo CD application manifests:
  - `backend.yaml`: Backend application definition.
  - `namespaces.yaml`: Namespace configuration.
  - `network-policies.yaml`: Network policy configuration.
- `backend/`: Helm chart for the backend service:
  - `Chart.yaml`: Helm chart metadata.
  - `values.yaml`: Default values for the chart.
  - `templates/`: Kubernetes resource templates:
    - `config-map.yaml`: ConfigMap template.
    - `deployment.yaml`: Deployment template.
    - `service.yaml`: Service template.
- `namespaces/`: Namespace manifests:
  - `firstnamespace.yaml`: Example namespace definition.
- `network-policies/`: Network policy manifests:
  - `backend-frontend.yaml`: Network policy between backend and frontend.

## Usage

1. **Argo CD App of Apps**
   - Deploy `app-of-apps.yaml` to Argo CD to bootstrap all applications.

2. **Helm Backend Chart**
   - Customize `backend/values.yaml` as needed.
   - Deploy using Helm or Argo CD.

3. **Namespaces & Network Policies**
   - Apply manifests in `namespaces/` and `network-policies/` for environment setup.

## Requirements

- Kubernetes cluster
- Argo CD
- Helm

## How to Deploy

1. Apply namespaces and network policies:
   ```sh
   kubectl apply -f namespaces/
   kubectl apply -f network-policies/
   ```
2. Deploy backend using Helm:
   ```sh
   helm install backend ./backend
   ```
3. Use Argo CD to manage applications:
   - Add `app-of-apps.yaml` to Argo CD.

## License

This project is licensed under the MIT License.

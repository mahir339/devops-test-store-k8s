# Core Lab Architecture

- **Ingress (`05-ingress.yaml`):** Routes HTTP traffic by host/path to the `web-svc` ClusterIP Service.
- **Service (`04-service.yaml`):** Exposes a stable virtual IP (`ClusterIP`) backed by ready Pod endpoints matching `app=core-demo`.
- **Deployment (`03-deployment.yaml`):** Manages Pod replicas, injects `ConfigMap` (`01-configmap.yaml`) and `Secret` (`02-secret.yaml`), enforces CPU/memory `requests` and `limits`, and runs `startupProbe`, `readinessProbe`, and `livenessProbe`.
- **Namespace (`00-namespace.yaml`):** Isolates all resources inside `core-lab`.

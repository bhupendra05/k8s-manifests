# k8s-manifests

> Production Kubernetes manifest collection. Copy what you need. Every manifest is commented, security-hardened, and follows best practices — resource limits, health probes, RBAC, NetworkPolicy, HPA with custom metrics.

![Kubernetes](https://img.shields.io/badge/kubernetes-1.28+-blue) ![License](https://img.shields.io/badge/license-MIT-green)

## Manifests

| File | What it configures |
|------|-------------------|
| `base/deployment/web-app.yaml` | Deployment with rolling update, resource limits, security context, liveness/readiness/startup probes, topology spread |
| `base/hpa/web-app-hpa.yaml` | HPA v2 — CPU + memory + custom metrics, scale-up/down behavior |
| `base/service/service.yaml` | ClusterIP service |
| `base/ingress/ingress.yaml` | nginx Ingress with TLS, rate limiting, CORS, cert-manager |
| `base/configmap/config.yaml` | ConfigMap for non-sensitive config |
| `base/networking/network-policy.yaml` | NetworkPolicy — deny-all then allow by label |
| `base/rbac/rbac.yaml` | ServiceAccount, Role, RoleBinding, ClusterRole |

---

## Quick Deploy

```bash
# Apply everything
kubectl apply -f base/

# Or apply individual resources
kubectl apply -f base/deployment/web-app.yaml
kubectl apply -f base/service/service.yaml
kubectl apply -f base/ingress/ingress.yaml
```

## Essential kubectl Commands

```bash
# Deployments
kubectl get deployments
kubectl rollout status deployment/web-app
kubectl rollout undo deployment/web-app      # rollback
kubectl set image deployment/web-app web-app=myrepo/web-app:v2

# Pods
kubectl get pods -l app=web-app
kubectl describe pod <pod-name>
kubectl logs <pod-name> --tail=100 -f
kubectl exec -it <pod-name> -- sh

# Scaling
kubectl scale deployment web-app --replicas=5
kubectl get hpa web-app-hpa -w

# ConfigMaps and Secrets
kubectl create configmap web-app-config --from-file=config.env
kubectl create secret generic web-app-secrets --from-literal=database-url="postgresql://..."

# Debugging
kubectl events --for pod/<pod-name>
kubectl top pods -l app=web-app
kubectl port-forward svc/web-app 8080:80
```

## Best Practices Checklist

**Security:**
- [ ] `runAsNonRoot: true`
- [ ] `readOnlyRootFilesystem: true`
- [ ] `allowPrivilegeEscalation: false`
- [ ] `capabilities: drop: [ALL]`
- [ ] `automountServiceAccountToken: false`
- [ ] Secrets from Vault / External Secrets, not hardcoded
- [ ] NetworkPolicy restricts ingress and egress

**Reliability:**
- [ ] `resources.requests` and `resources.limits` set on every container
- [ ] `livenessProbe`, `readinessProbe`, `startupProbe` configured
- [ ] `minReplicas >= 2` for HA
- [ ] `topologySpreadConstraints` to spread across nodes
- [ ] `PodDisruptionBudget` to survive node drains
- [ ] `revisionHistoryLimit` set for rollback

**Observability:**
- [ ] Prometheus scrape annotations
- [ ] Structured JSON logging
- [ ] Resource requests sized based on actual usage

## License

MIT © bhupendra05

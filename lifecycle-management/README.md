# Application Lifecycle Management — Hands-on Lab

Hands-on evidence for issue [`tech-devops-ltda/devops-joaofmds#5`](https://github.com/tech-devops-ltda/devops-joaofmds/issues/5).

## Environment

- **Namespace:** `lifecycle-lab` ([`namespace.yaml`](./namespace.yaml))
- **Application:** `stefanprodan/podinfo` exposed via `NodePort` (`9898:31157`)
- **Metrics:** `metrics-server` verified running with `kubectl top node`

## Files

| File | Description |
| :--- | :--- |
| [`namespace.yaml`](./namespace.yaml) | Isolated `lifecycle-lab` namespace |
| [`podinfo-configmap.yaml`](./podinfo-configmap.yaml) | Non-sensitive app configuration (`PODINFO_UI_MESSAGE`, `PODINFO_UI_COLOR`, `PODINFO_LEVEL`) |
| [`podinfo-secret.yaml`](./podinfo-secret.yaml) | Bitnami `SealedSecret` for `PODINFO_JWT_SECRET` (safe to commit to Git) |
| [`podinfo-service.yaml`](./podinfo-service.yaml) | `NodePort` Service exposing port `9898` |
| [`podinfo-deployment.yaml`](./podinfo-deployment.yaml) | Deployment with ConfigMap, Secret, resource requests/limits, InitContainer, logging sidecar, `command`/`args`, probes, and multiple replicas |
| [`podinfo-hpa.yaml`](./podinfo-hpa.yaml) | CPU-based `HorizontalPodAutoscaler` (`autoscaling/v2`, target `50%` utilization, `minReplicas: 1`, `maxReplicas: 10`) |

## 1. Deployment Architecture

The `podinfo` Deployment runs in `lifecycle-lab` with `replicas: 2` and satisfies all exercise requirements:

- **ConfigMap & Secret:** Injected via `envFrom` (`podinfo-configmap` and `podinfo-secret` from `SealedSecret`).
- **Resource Requests & Limits:** Defined on all containers (`requests: 20m CPU / 32Mi`, `limits: 100m CPU / 64Mi`).
- **InitContainer (`init-busybox`):** Writes a UTC startup timestamp and the Pod name (injected via Downward API `metadata.name`) to `/logs/podinfo.log`.
- **Logging Sidecar (`sidecar-busybox`):** Native Kubernetes sidecar (`initContainers` with `restartPolicy: Always`) streaming `/logs/podinfo.log` to `stdout` using `tail -n+1 -F /logs/podinfo.log`.
- **Shared Volume:** `emptyDir` (`sizeLimit: 50Mi`) mounted at `/logs` across containers.
- **`command` and `args`:** Configured on `podinfo`, `init-busybox`, and `sidecar-busybox`.
- **Probes:** `livenessProbe` (`/healthz`) and `readinessProbe` (`/readyz`) on port `http` (`9898`).

### Verification of InitContainer & Sidecar Logs

```text
$ kubectl logs podinfo-5fcdfcf8dc-lxrf6 -c sidecar-busybox | head -n 5
Wed Dec 30 10:19:32 UTC 2026 Pod: podinfo-5fcdfcf8dc-lxrf6 starting
{"level":"info","ts":"2026-12-30T10:19:33.788Z","caller":"podinfo/main.go:175","msg":"Starting podinfo","version":"6.17.0",...}
```

## 2. Rollout, Controlled Failure, & Rollback

### Upgrade to `7.1.0`

Updated the container image from `stefanprodan/podinfo:6.17.0` to `stefanprodan/podinfo:7.1.0` and added the top-level annotation `kubernetes.io/change-cause: "Update to version 7.1.0"`.

```text
$ kubectl apply -f podinfo-deployment.yaml
deployment.apps/podinfo configured

$ kubectl rollout status deploy podinfo
deployment "podinfo" successfully rolled out

$ kubectl rollout history deploy podinfo
deployment.apps/podinfo
REVISION  CHANGE-CAUSE
...
9         Update to version 7.1.0
```

### Controlled Failure & Diagnosis

- A subsequent revision (`Deploy experimental release`) failed to complete its rollout.
- **Root cause:** `readinessProbe.httpGet.path` was changed from `/readyz` to `/ready`, which does not exist in `podinfo`, causing new Pods to fail readiness checks while existing healthy `7.1.0` Pods kept serving traffic.

### Rollback & Recovery Verification

Performed a rollback to the previous healthy revision using `kubectl rollout undo`:

```text
$ kubectl get pods,rs -n lifecycle-lab
NAME                           READY   STATUS    RESTARTS   AGE
pod/podinfo-6798dd44cf-d6c2f   2/2     Running   0          32m
pod/podinfo-6798dd44cf-kdpk8   2/2     Running   0          32m
```

The healthy ReplicaSet `podinfo-6798dd44cf` returned to `2/2 Ready`, while the broken ReplicaSet `podinfo-56559cd745` was scaled down to `0`.

## 3. Manual Scaling & HPA

### Manual Scaling (No New ReplicaSet)

Scaled `deployment/podinfo` from `2` → `4` → `2` and confirmed the same ReplicaSet (`podinfo-6798dd44cf`) handled the change without creating a new ReplicaSet:

```text
$ kubectl scale deploy podinfo --replicas=4
deployment.apps/podinfo scaled

$ kubectl get rs -n lifecycle-lab
podinfo-6798dd44cf   4   4   4   39m

$ kubectl scale deploy podinfo --replicas=2
deployment.apps/podinfo scaled

$ kubectl get rs -n lifecycle-lab
podinfo-6798dd44cf   2   2   2   40m
```

### CPU-based HPA: Scale-up & Scale-down

Generated HTTP load against the NodePort (`192.168.1.111:31157`) with a temporary `busybox` pod:

```sh
kubectl run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://192.168.1.111:31157; done"
```

Observed HPA transitions (`kubectl get hpa -w`):

```text
podinfo   Deployment/podinfo   cpu: 5%/50%    1   10   2   15s
podinfo   Deployment/podinfo   cpu: 31%/50%   1   10   2   4m30s
podinfo   Deployment/podinfo   cpu: 63%/50%   1   10   2   4m45s
podinfo   Deployment/podinfo   cpu: 55%/50%   1   10   3   5m
podinfo   Deployment/podinfo   cpu: 45%/50%   1   10   3   5m15s
podinfo   Deployment/podinfo   cpu: 5%/50%    1   10   3   6m30s
```

From `kubectl describe hpa podinfo -n lifecycle-lab` events:

- **Scale-up:** `New size: 3; reason: cpu resource utilization (percentage of request) above target`
- **Scale-down:** `New size: 2` → `New size: 1` (`reason: All metrics below target`, after the stabilization window)

### Removing CPU Request

After removing `resources.requests.cpu` from the `podinfo` container:

- `TARGETS` changed to `cpu: <unknown>/50%`.
- `ScalingActive` condition became `False` (`FailedGetResourceMetric`):
  > `missing request for cpu in container podinfo of Pod podinfo-5cb68df89-8fp26`
- **Why:** With `type: Utilization`, the HPA calculates CPU usage as a percentage of the container's CPU `request` (`current_usage / cpu_request`). Without a `request`, there is no denominator, so the HPA cannot compute utilization and stops scaling.

# Lab Sheet 4 — Kubernetes

## Exercise 1 — Kubernetes components

1. **etcd:** Stores the cluster's persistent state and configuration. Without it, Kubernetes cannot reliably remember the cluster state.
2. **kube-apiserver:** Provides the API through which users and cluster components communicate with Kubernetes.
3. **kube-scheduler:** Assigns newly created Pods to suitable nodes. Without it, unscheduled Pods would remain pending.

## Exercise 2 — Service selectors

**(a)** A Service uses label selectors to find matching Pods. Kubernetes maintains EndpointSlices containing the addresses and ports of those Pods.

**(b)** Changing the selector to `app: scoreboard-v2` resulted in no matching Pods because the existing Pods were labelled `app: scoreboard`. The EndpointSlice therefore had no usable endpoints. Restoring the original selector brought the endpoint back.

## Exercise 3 — Readiness and liveness probes

**(a)** After changing the database path to an invalid location, the new Pod remained running but became unready (`0/1`). Its EndpointSlice entry showed `ready: false`, while the old healthy Pod remained ready.

**(b)** After changing the liveness probe to `/readyz`, the container restarted 5 times in approximately two minutes and briefly entered `CrashLoopBackOff`.

**(c)** Readiness determines whether a Pod receives Service traffic. Liveness determines whether Kubernetes should restart a container.

**(d)** Using database readiness as a liveness check caused unnecessary restarts. Restarting the application could not fix the unavailable database and made the application less stable.

## Exercise 4 — Deployment rollback

**(a)** The new Pod entered `ErrImagePull` because the specified image did not exist. The old Pod remained running, and the smoke test passed using the previous version.

**(b)** The Deployment's default `RollingUpdate` strategy kept the old available Pod while waiting for the replacement to become ready.

**(c)** `kubectl rollout undo` restored the previous working Deployment revision. The rollback completed successfully, and the original Pod was running again.

**(d)** No. The rollback changed the live Kubernetes Deployment, not `k8s/deployment.yaml`. The YAML file continued to contain the correct image tag.

## Exercise 5 — Git as the source of truth

**(a)** No. Direct changes made using commands such as `kubectl set env`, `kubectl patch`, `kubectl set image`, and `kubectl scale` are not automatically recorded in the repository. A colleague reading only the Git files would not see those temporary changes.

**(b)** GitOps tools such as Argo CD and Flux continuously compare the desired state stored in Git with the live cluster state and reconcile differences.

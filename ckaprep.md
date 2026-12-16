# Certified Kubernetes Administrator (CKA) – Exam Preparation

## My CKA Preparation

**Objective:** Prepare for the Certified Kubernetes Administrator (CKA) certification by developing strong hands-on Kubernetes administration skills.

**Primary Focus:** Building `kubectl` command muscle memory through daily hands-on exercises, troubleshooting, and practical cluster administration.

**Practice Environment:**
- Operating System: Windows 11
- Terminal: Windows PowerShell 5.1
- Kubernetes Distribution: Minikube
- Container Runtime: Docker
- Kubernetes CLI: kubectl
- Monitoring Stack: Prometheus and Grafana
- Lab Project: KubeVista

---

# 1. CKA Hands-on Learning Roadmap

## 1.1 Cluster Architecture

Understand the Kubernetes architecture and the responsibilities of individual components.

- [ ] Nodes and Control Plane
- [ ] kube-apiserver
- [ ] etcd
- [ ] kube-scheduler
- [ ] kube-controller-manager
- [ ] kubelet
- [ ] kube-proxy

## 1.2 Workloads and Scheduling

Learn how Kubernetes manages application workloads.

- [ ] Pods
- [ ] Deployments
- [ ] ReplicaSets
- [ ] DaemonSets
- [ ] StatefulSets
- [ ] Jobs
- [ ] CronJobs

## 1.3 Scheduling and Node Maintenance

Practise node administration and workload scheduling.

- [ ] Cordon
- [ ] Uncordon
- [ ] Drain
- [ ] Taints and Tolerations
- [ ] Node Selectors
- [ ] Node Affinity
- [ ] Pod Affinity and Anti-Affinity

## 1.4 Services and Networking

Understand Kubernetes service discovery and networking.

- [ ] ClusterIP
- [ ] NodePort
- [ ] LoadBalancer
- [ ] CoreDNS
- [ ] NetworkPolicies
- [ ] Pod Networking
- [ ] Service Discovery

## 1.5 Storage

Learn how Kubernetes manages persistent and ephemeral storage.

- [ ] PersistentVolumes (PV)
- [ ] PersistentVolumeClaims (PVC)
- [ ] StorageClass
- [ ] Access Modes
- [ ] Volume Mounts
- [ ] emptyDir Volumes
- [ ] Persistent Storage

## 1.6 Configuration and Security

Understand application configuration, identity, authentication and authorization.

- [ ] ConfigMaps
- [ ] Secrets
- [ ] ServiceAccounts
- [ ] RBAC
- [ ] Roles
- [ ] ClusterRoles
- [ ] RoleBindings
- [ ] ClusterRoleBindings
- [ ] Security Contexts

## 1.7 Troubleshooting

Develop practical troubleshooting skills for Kubernetes workloads and infrastructure.

- [ ] CrashLoopBackOff
- [ ] ImagePullBackOff
- [ ] Pending Pods
- [ ] Node NotReady
- [ ] Pod Scheduling Failures
- [ ] Application Logs
- [ ] Kubernetes Events
- [ ] Resource Constraints
- [ ] Service Connectivity Issues

---

# 2. Prerequisite Commands – Minikube and Kubernetes Environment

Before beginning daily CKA exercises, verify that the Kubernetes environment is healthy.

## 2.1 Check Minikube Status

```powershell
minikube status
```

Check the current Minikube profile:

```powershell
minikube profile list
```

## 2.2 Update Minikube Context

Update the Kubernetes context if the API server endpoint has changed.

```powershell
minikube update-context -p minikube
```

Check the current context:

```powershell
kubectl config current-context
```

View the active Kubernetes configuration:

```powershell
kubectl config view --minify
```

## 2.3 Restart the Kubernetes Control Plane

Use this procedure when a restart is required.

Stop Minikube:

```powershell
minikube stop -p minikube
```

Start Minikube using the Docker driver:

```powershell
minikube start -p minikube --driver=docker
```

Wait for the startup process to complete.

> Note: A normal Minikube restart does not require deleting the cluster. Preserve existing Kubernetes resources and configuration.

---

# 3. Verify Kubernetes Cluster Health

After starting Minikube, execute the following commands.

## 3.1 Verify Minikube Components

```powershell
minikube status
```

Expected healthy status:

```text
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

## 3.2 Verify Kubernetes API Server

```powershell
kubectl cluster-info
```

## 3.3 Verify Kubernetes Nodes

```powershell
kubectl get nodes
```

Get detailed node information:

```powershell
kubectl get nodes -o wide
```

## 3.4 Verify All Kubernetes Pods

```powershell
kubectl get pods -A
```

Get pods with additional information:

```powershell
kubectl get pods -A -o wide
```

## 3.5 Verify Kubernetes Namespaces

```powershell
kubectl get namespaces
```

---

# 4. Verify KubeVista Monitoring Environment

My Kubernetes lab includes Prometheus and Grafana for monitoring and observability practice.

Before starting exercises, verify that the monitoring stack is operational.

## 4.1 Check Monitoring Pods

```powershell
kubectl get pods -n monitoring
```

Get additional pod details:

```powershell
kubectl get pods -n monitoring -o wide
```

## 4.2 Check Monitoring Services

```powershell
kubectl get svc -n monitoring
```

## 4.3 Check Persistent Volume Claims

```powershell
kubectl get pvc -n monitoring
```

## 4.4 Access Grafana

Start port forwarding:

```powershell
kubectl port-forward -n monitoring svc/kubevista-grafana 3000:80
```

Open Grafana:

http://localhost:3000

---

# 5. Kubectl Command Muscle Memory

Maintain a collection of frequently used Kubernetes commands.

## 5.1 Cluster and Node Commands

```powershell
kubectl cluster-info

kubectl get nodes

kubectl get nodes -o wide

kubectl describe node minikube

kubectl get namespaces
```

## 5.2 Pod Commands

```powershell
kubectl get pods

kubectl get pods -A

kubectl get pods -o wide

kubectl describe pod <pod-name>

kubectl logs <pod-name>

kubectl logs <pod-name> --previous

kubectl exec -it <pod-name> -- /bin/sh

kubectl delete pod <pod-name>
```

## 5.3 Workload Commands

```powershell
kubectl get deployments

kubectl get replicasets

kubectl get daemonsets -A

kubectl get statefulsets -A

kubectl get jobs -A

kubectl get cronjobs -A
```

## 5.4 Scheduling and Maintenance Commands

```powershell
kubectl cordon <node-name>

kubectl uncordon <node-name>

kubectl drain <node-name> --ignore-daemonsets

kubectl describe node <node-name>

kubectl get nodes
```

Important options:

- `--ignore-daemonsets`: Ignore DaemonSet-managed pods during drain.
- `--force`: Allow deletion of eligible unmanaged pods.
- `--delete-emptydir-data`: Allow eviction of pods using emptyDir storage, acknowledging local data loss.

Always inspect workloads and storage before using destructive options.

## 5.5 Troubleshooting Commands

```powershell
kubectl describe pod <pod-name>

kubectl logs <pod-name>

kubectl get events -A --sort-by=.metadata.creationTimestamp

kubectl get pods -A -o wide

kubectl describe node <node-name>

kubectl top nodes

kubectl top pods -A
```

---

# 6. Daily CKA Progress Tracker

Use this section to track daily preparation.

| Date | Topic | Commands / Practical Exercises | Status | Notes |
|---|---|---|---|---|
| 17-Dec-2026 | Minikube environment | Status, update-context, cluster-info | Completed | Fixed stale kubeconfig endpoint |
| 17-Dec-2026 | Node maintenance | cordon, drain, uncordon | In Progress | Practised cordon and drain; studied DaemonSets and emptyDir |
| | | | Not Started | |
| | | | Not Started | |
| | | | Not Started | |

## Daily Learning Notes

### Date: 17-Dec-2026

**Topics Practised:**
- [x] Minikube status and context management
- [x] Kubernetes cluster connectivity
- [x] kubectl cordon
- [x] kubectl drain
- [x] --ignore-daemonsets
- [x] Understanding unmanaged pods
- [x] Understanding emptyDir storage protection

**Important Learnings:**

1. Cordon prevents new pods from being scheduled on a node.
2. Drain evicts eligible existing pods from a node.
3. Uncordon restores scheduling.
4. DaemonSet pods are not evicted by drain when using --ignore-daemonsets.
5. Unmanaged pods may require --force.
6. Pods using emptyDir may require --delete-emptydir-data.
7. Draining a single-node cluster can cause service disruption because there are no alternative nodes.

**Challenges Encountered:**

- Minikube API server was initially unavailable.
- Kubeconfig pointed to an outdated API endpoint.
- Minikube update-context corrected the API server endpoint.
- Kubelet and API server required recovery.
- Drain was blocked by unmanaged pods and local storage protection.

**Next Topic:**

Practise node scheduling using taints, tolerations and node selectors.

---

# 7. Daily Practice Rules

1. Execute commands manually rather than simply reading documentation.
2. Understand what each command changes in the cluster.
3. Verify every operation using kubectl get and kubectl describe.
4. Learn imperative commands to save time during the CKA exam.
5. Practise troubleshooting using kubectl logs, describe and events.
6. Understand the impact of destructive commands before executing them.
7. Maintain daily progress notes and record errors encountered.
8. Practise using multiple nodes for scheduling, draining and rescheduling exercises.

---

# 8. Official CKA Preparation Resources

- CKA Certification: https://training.linuxfoundation.org/certification/certified-kubernetes-administrator-cka/
- Kubernetes Documentation: https://kubernetes.io/docs/
- kubectl Reference: https://kubernetes.io/docs/reference/kubectl/
- Kubernetes Tasks: https://kubernetes.io/docs/tasks/

---

# 9. Overall Preparation Goal

**Primary Goal:** Develop the practical Kubernetes administration skills required to pass the Certified Kubernetes Administrator (CKA) examination.

**Daily Focus:**

- Build kubectl command muscle memory.
- Perform hands-on cluster administration.
- Understand scheduling and workload management.
- Troubleshoot real Kubernetes failures.
- Practise time-bound CKA scenarios.
- Document daily learning and progress.

**Approach:** Learn → Execute → Verify → Troubleshoot → Document → Repeat.


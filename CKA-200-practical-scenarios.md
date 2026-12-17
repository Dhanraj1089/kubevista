# CKA 200 Practical Scenario Question Bank

Hands-on lab exercises for the **Certified Kubernetes Administrator (CKA)** exam, organised by the official exam domains and **weighted to match the official exam weights**. These are independently designed practice exercises, not leaked or actual exam questions.

## Exam facts (verified December 2026)

| Item | Detail |
|---|---|
| Format | Online, proctored, performance-based tasks on live clusters |
| Duration | 2 hours |
| Tasks | 15 to 20 |
| Passing score | 66% (partial credit is given, so never leave a task blank) |
| Price | $445, includes one free retake (per CNCF page; confirm when booking) |
| Allowed resources | Official Kubernetes documentation |
| Kubernetes version | Moves with releases, roughly 4 to 8 weeks behind. Sources disagree on the current version, so **check the CNCF CKA page and the Linux Foundation FAQ before you book** and practise on that minor version |

Official sources: [CNCF CKA page](https://www.cncf.io/training/certification/cka/) and the [curriculum repo](https://github.com/cncf/curriculum).

## Coverage and weights

| Domain | Exam weight | Scenarios | Numbers |
|---|---|---|---|
| Cluster Architecture, Installation & Configuration | 25% | 50 | 1-50 |
| Workloads & Scheduling | 15% | 30 | 51-80 |
| Services & Networking | 20% | 40 | 81-120 |
| Storage | 10% | 20 | 121-140 |
| Troubleshooting | 30% | 60 | 141-200 |
| **Total** | 100% | **200** | 1-200 |

## Which environment do I need?

Each scenario is tagged:

- `mk` : works on Minikube (a 2 to 3 node profile is ideal)
- `mk+` : Minikube plus an addon or CNI (metrics-server, ingress, Calico/Cilium for NetworkPolicy, Gateway API CRDs)
- `kubeadm` : needs a real kubeadm-built cluster (1 control plane + 2 workers on VMs, for example Multipass, Vagrant or VirtualBox) because you must edit static Pod manifests, restart kubelet, upgrade or restore etcd

```bash
# Minikube profile for most scenarios
minikube start --nodes 3 --cni=calico
minikube addons enable metrics-server
minikube addons enable ingress   # check which controller it installs; see the Ingress note below
```

> **Notes:** `kubeadm`-tagged scenarios cannot be faithfully practised on Minikube (36 of the 200 scenarios, mostly cluster lifecycle and control-plane troubleshooting).  Minikube's default CNI does not enforce NetworkPolicy, hence `--cni=calico`. A LoadBalancer Service needs `minikube tunnel`. I have not re-verified this in this session, but the upstream ingress-nginx project was announced for retirement in 2026, so check what your Ingress addon installs and practise Gateway API as well.

# Domain 1: Cluster Architecture, Installation & Configuration (25%)

*Focus: kubeadm, etcd, RBAC, certificates, Helm, Kustomize, CRDs, CNI/CSI/CRI*

## Cluster setup, lifecycle & etcd

- [ ] **1. Initialize a Kubernetes Cluster** : Install Kubernetes with kubeadm and run `kubeadm init` with a specified pod CIDR. Configure kubectl access for a regular user. `kubeadm`
- [ ] **2. Join a Worker Node** : Generate a join command with `kubeadm token create --print-join-command`, join a worker and verify it reaches Ready. `kubeadm`
- [ ] **3. Recover from an Expired Join Token** : A join fails because the token expired. List tokens, create a new one and compute the CA cert hash with OpenSSL. `kubeadm`
- [ ] **4. Install and Configure a Container Runtime** : Install containerd, enable the systemd cgroup driver and verify the runtime with `crictl`. `kubeadm`
- [ ] **5. Install a CNI Plugin** : Install Calico or Flannel. Verify nodes become Ready and CoreDNS Pods reach Running. `kubeadm`
- [ ] **6. Build a Highly Available Control Plane** : Use `--control-plane-endpoint`, join a second control-plane node and explain stacked vs external etcd topologies. `kubeadm`
- [ ] **7. Drain a Node** : Safely drain a worker for maintenance (handle DaemonSet Pods and emptyDir data) and confirm workloads reschedule. `mk`
- [ ] **8. Cordon and Uncordon a Node** : Prevent new scheduling on a node, verify existing Pods keep running, then make it schedulable again. `mk`
- [ ] **9. Upgrade the Control Plane** : Upgrade a control-plane node to a specified version using `kubeadm upgrade plan/apply`, then upgrade kubelet and kubectl. `kubeadm`
- [ ] **10. Upgrade Worker Nodes** : Upgrade workers one at a time (drain, upgrade, uncordon) without unnecessary disruption. `kubeadm`
- [ ] **11. Backup etcd** : Create an etcd snapshot with `etcdctl snapshot save` using the correct endpoint and TLS flags, saved to a specified path. `kubeadm`
- [ ] **12. Restore etcd** : Restore a snapshot to a new data directory, update the etcd static Pod manifest and verify cluster data is recovered. `kubeadm`
- [ ] **13. Check etcd Health** : Use `etcdctl endpoint health`, `endpoint status` and `member list` to verify the etcd cluster. `kubeadm`
- [ ] **14. Inspect Cluster Certificates** : Identify certificate expiration dates using `kubeadm certs check-expiration` and `openssl x509`. `kubeadm`
- [ ] **15. Renew Kubernetes Certificates** : Renew the relevant control-plane certificates and verify their new validity. `kubeadm`
- [ ] **16. Inspect kubeadm and kubelet Configuration** : Locate and read the `kubeadm-config` ConfigMap, `/var/lib/kubelet/config.yaml` and `/etc/kubernetes/`. `kubeadm`
- [ ] **17. Modify a Control Plane Component** : Edit the kube-apiserver static Pod manifest (for example `--service-node-port-range`), wait for the restart and verify. `kubeadm`
- [ ] **18. Configure a Static Pod** : Create a static Pod using a manifest in the kubelet static Pod directory. Confirm it cannot be deleted through the API. `mk`
- [ ] **19. Inspect Kubernetes Components** : Identify the responsibilities and health of the API Server, Scheduler, Controller Manager, etcd, kubelet and kube-proxy. `mk`

## RBAC

- [ ] **20. Create a ServiceAccount** : Create a ServiceAccount called `developer-sa` in a specified namespace. `mk`
- [ ] **21. Create a Role** : Allow a subject to get, list and watch Pods in a particular namespace. `mk`
- [ ] **22. Create a RoleBinding** : Bind a specified Role to a ServiceAccount. `mk`
- [ ] **23. Create a ClusterRole** : Grant read-only access to Nodes across the cluster. `mk`
- [ ] **24. Create a ClusterRoleBinding** : Bind a ClusterRole to a specified user or ServiceAccount. `mk`
- [ ] **25. Inspect Effective Permissions** : Use `kubectl auth can-i` (with `--as system:serviceaccount:<ns>:<name>` and `--list`) to verify what a ServiceAccount can do. `mk`
- [ ] **26. Restrict by resourceNames and Subresources** : Create a Role allowing access only to one named ConfigMap and to `pods/log`. `mk`
- [ ] **27. Namespace-scoped Use of a ClusterRole** : Bind a ClusterRole with a RoleBinding so permissions apply to a single namespace only. Verify it is denied elsewhere. `mk`
- [ ] **28. Aggregated ClusterRole** : Create a ClusterRole using an `aggregationRule` and label other ClusterRoles so their rules are merged. `mk`
- [ ] **29. Create a Certificate-based User** : Generate a key and CSR, submit a CertificateSigningRequest, approve it, then grant the user permissions with RBAC. `mk`
- [ ] **30. Create a Short-lived ServiceAccount Token** : Use `kubectl create token` with a duration, then call the API with it and confirm what it can access. `mk`

## Cluster configuration & extensibility

- [ ] **31. Configure Multiple Namespaces** : Create development, testing and production namespaces and deploy resources into each. `mk`
- [ ] **32. Configure kubeconfig Contexts** : Create and switch between multiple contexts, clusters, users and default namespaces. `mk`
- [ ] **33. Build a kubeconfig for a New User** : Use `kubectl config set-cluster/set-credentials/set-context` with `--embed-certs` to produce a working kubeconfig file. `mk`
- [ ] **34. Configure a ResourceQuota** : Limit Pod count, CPU and memory in a namespace and observe the rejection when exceeded. `mk`
- [ ] **35. Configure a LimitRange** : Set default requests/limits and min/max values for containers in a namespace. `mk`
- [ ] **36. Manage Node Labels and Annotations** : Add, change and remove labels and annotations on nodes and select nodes with label selectors. `mk`
- [ ] **37. Explore API Resources** : Use `kubectl api-resources`, `api-versions` and `explain` to find a resource's group, version, scope and required fields. `mk`
- [ ] **38. Install an Application with Helm** : Add a repository, search a chart and install it with overridden values (`--set` and `-f values.yaml`). `mk`
- [ ] **39. Upgrade, Roll Back and Remove a Helm Release** : Use `helm upgrade`, `history`, `rollback`, `uninstall` and `helm template`. `mk`
- [ ] **40. Kustomize Base and Overlay** : Build a base and a production overlay changing replicas and name prefix. Apply with `kubectl apply -k`. `mk`
- [ ] **41. Kustomize Patches and Generators** : Patch an image tag and generate a ConfigMap with `configMapGenerator`. `mk`
- [ ] **42. Create a CustomResourceDefinition** : Create a CRD, then create and list custom resources of that kind. `mk`
- [ ] **43. Inspect an Operator** : Install an operator (for example cert-manager), then identify its CRDs, controller Deployment and a managed custom resource. `mk`
- [ ] **44. Identify CNI, CSI and CRI** : Find which CNI, CSI driver and container runtime the cluster uses and where their configuration lives (`/etc/cni/net.d`, `csidrivers`, `crictl info`). `mk`
- [ ] **45. Use crictl on a Node** : List Pods, containers and images with `crictl` and read a container's logs directly from the runtime. `mk`
- [ ] **46. Export and Recreate Resources in Another Namespace** : Export a Deployment, Service and ConfigMap as YAML and recreate them cleanly in another namespace. `mk`
- [ ] **47. Change kubelet Configuration** : Change a kubelet setting (for example `maxPods`) in its config file, restart the kubelet and verify the node reports it. `kubeadm`
- [ ] **48. ServiceAccount with imagePullSecrets** : Create a ServiceAccount that pulls from a private registry secret and disable token automounting. `mk`
- [ ] **49. Check Version Skew** : Compare kubectl, API server, kubelet and kube-proxy versions and state which skew the policy allows. `mk`
- [ ] **50. Audit RBAC Bindings** : List every ClusterRoleBinding and RoleBinding granting access to a subject using `-o wide`, jsonpath or custom-columns. `mk`

# Domain 2: Workloads & Scheduling (15%)

*Focus: Deployments, rollouts, configuration, probes, resources, scheduling*

## Pods and Deployments

- [ ] **51. Create a Pod** : Create an Nginx Pod with a specified image and label. `mk`
- [ ] **52. Generate YAML with Dry-run** : Use `--dry-run=client -o yaml` to generate a Pod and a Deployment manifest, edit them and apply. `mk`
- [ ] **53. Create a Deployment** : Deploy an application with five replicas using a specified container image. `mk`
- [ ] **54. Scale a Deployment** : Increase the replica count from three to eight. `mk`
- [ ] **55. Rolling Update** : Update a Deployment to a newer image without downtime where possible. `mk`
- [ ] **56. Tune Rolling Update Strategy** : Set `maxSurge` and `maxUnavailable` and observe the rollout behaviour. `mk`
- [ ] **57. Rollback a Deployment** : Roll back a Deployment to its previous revision, then to a specific revision. `mk`
- [ ] **58. Pause and Resume a Deployment** : Pause a rollout, make multiple changes and resume it. `mk`
- [ ] **59. Create a Multi-container Pod** : Create a Pod containing an application container and a sidecar container. `mk`
- [ ] **60. Configure Init Containers** : Create a Pod where an init container completes a setup task before the application starts. `mk`
- [ ] **61. Configure Environment Variables** : Inject environment variables directly into a container specification. `mk`
- [ ] **62. Use ConfigMaps** : Create a ConfigMap and inject its values into a Pod as environment variables. `mk`
- [ ] **63. Mount a ConfigMap as a Volume** : Mount a ConfigMap as files, update it and observe when the Pod sees the change (and why `subPath` does not update). `mk`
- [ ] **64. Use Secrets** : Create a Secret and mount it into a container as a volume. `mk`
- [ ] **65. Configure Liveness Probes** : Configure a liveness probe to restart an unhealthy container. `mk`
- [ ] **66. Configure Readiness Probes** : Configure readiness checks so traffic is sent only to ready containers. `mk`
- [ ] **67. Configure Startup Probes** : Configure a startup probe for an application that takes a long time to initialize. `mk`
- [ ] **68. Configure Resource Requests and Limits** : Set CPU and memory requests and limits for containers and check the resulting QoS class. `mk`

## Scheduling and workload control

- [ ] **69. Node Selector** : Schedule a Pod only on a node with a specified label. `mk`
- [ ] **70. Node Affinity** : Configure required node affinity for a particular workload. `mk`
- [ ] **71. Pod Affinity** : Schedule two related Pods on the same node. `mk`
- [ ] **72. Pod Anti-affinity** : Ensure replicas of an application are distributed across different nodes. `mk`
- [ ] **73. Topology Spread Constraints** : Spread replicas evenly across nodes or zones with `topologySpreadConstraints`. `mk`
- [ ] **74. Taints and Tolerations** : Taint a node and schedule a specific Pod that tolerates the taint. `mk`
- [ ] **75. Priority and Preemption** : Create a PriorityClass and show a high-priority Pod preempting a lower-priority one. `mk`
- [ ] **76. Create a DaemonSet** : Deploy a monitoring agent on every eligible worker node. `mk`
- [ ] **77. Create a Job** : Run a batch Job with `completions`, `parallelism` and `backoffLimit` set. `mk`
- [ ] **78. Create a CronJob** : Schedule a backup Job to run periodically; set `concurrencyPolicy` and history limits. `mk`
- [ ] **79. Configure a Pod Disruption Budget** : Keep a minimum number of replicas available during voluntary disruptions (test with a drain). `mk`
- [ ] **80. Configure Horizontal Pod Autoscaling** : Configure an HPA to scale a Deployment based on CPU utilization (needs metrics-server). `mk+`

# Domain 3: Services & Networking (20%)

*Focus: Services, DNS, NetworkPolicy, Ingress, Gateway API*

## Kubernetes Services

- [ ] **81. Create a ClusterIP Service** : Expose an application internally using a ClusterIP Service. `mk`
- [ ] **82. Create a NodePort Service** : Expose an application using a NodePort Service. `mk`
- [ ] **83. Create a LoadBalancer Service** : Configure a LoadBalancer Service (on Minikube, run `minikube tunnel`). `mk+`
- [ ] **84. Expose a Deployment** : Use `kubectl expose` to expose an existing Deployment. `mk`
- [ ] **85. Service Selector Matching** : Troubleshoot a Service that is not selecting the intended Pods because of incorrect labels. `mk`
- [ ] **86. Verify EndpointSlices** : Inspect EndpointSlices and verify a Service routes traffic to the correct Pods. `mk`
- [ ] **87. Access a Service Internally** : Reach an application through its Service DNS name from another Pod. `mk`
- [ ] **88. Access a Service Across Namespaces** : Connect to a Service in a different namespace using its DNS name. `mk`
- [ ] **89. Create a Headless Service** : Create a Service with `clusterIP: None` and verify its DNS records. `mk`
- [ ] **90. Configure Service Ports** : Correct mismatched `port`, `targetPort` and `containerPort` settings. `mk`
- [ ] **91. Create an ExternalName Service** : Map a Service name to an external DNS name and verify resolution from a Pod. `mk`
- [ ] **92. Use kubectl port-forward** : Forward a local port to a Pod and to a Service to test an application. `mk`
- [ ] **93. Set externalTrafficPolicy** : Compare `Cluster` and `Local` on a NodePort Service and explain the effect on source IP and routing. `mk`
- [ ] **94. Troubleshoot Service Connectivity** : Diagnose a Service that exists but cannot be accessed from a client Pod. `mk`

## DNS and cluster networking

- [ ] **95. Inspect CoreDNS** : Verify CoreDNS Pods and inspect their logs. `mk`
- [ ] **96. Troubleshoot DNS Resolution** : Investigate why one Pod cannot resolve another Service by DNS name. `mk`
- [ ] **97. Configure CoreDNS** : Modify the CoreDNS ConfigMap to implement a specified DNS configuration (for example a stub domain). `mk`
- [ ] **98. Test Pod-to-Pod Communication** : Verify communication between Pods on different worker nodes. `mk`
- [ ] **99. Inspect Pod IP Addresses** : Identify Pod IPs and verify their network connectivity. `mk`
- [ ] **100. Customize Pod DNS** : Use `dnsPolicy`, `dnsConfig` and `hostAliases` and inspect `/etc/resolv.conf` (including `ndots`). `mk`
- [ ] **101. StatefulSet Pod DNS** : Verify stable per-Pod DNS names via a headless Service for a StatefulSet. `mk`
- [ ] **102. Identify Cluster CIDRs** : Find the Pod CIDR, Service CIDR and per-node Pod ranges. `mk`
- [ ] **103. Inspect kube-proxy** : Identify the kube-proxy mode, read its ConfigMap and logs, and look at the Service rules it programs on a node. `mk`

## NetworkPolicy (needs a CNI that enforces policies, e.g. Calico or Cilium)

- [ ] **104. Configure NetworkPolicy** : Deny all ingress traffic to Pods in a namespace. `mk+`
- [ ] **105. Allow Specific Ingress Traffic** : Allow traffic only from Pods with a particular label. `mk+`
- [ ] **106. Configure Egress NetworkPolicy** : Restrict outgoing traffic from selected Pods. `mk+`
- [ ] **107. Allow DNS Traffic** : Permit DNS queries while restricting other egress traffic. `mk+`
- [ ] **108. Allow Traffic from Another Namespace** : Use a `namespaceSelector` to allow ingress only from a specific namespace. `mk+`
- [ ] **109. AND vs OR in Policy Selectors** : Write one policy where `podSelector` and `namespaceSelector` are combined (AND) and one where they are separate (OR). Prove the difference. `mk+`
- [ ] **110. Egress with ipBlock** : Allow egress to a CIDR with an `except` range and a specific port. `mk+`

## Ingress and Gateway API

- [ ] **111. Install an Ingress Controller and IngressClass** : Enable or install a controller, inspect its IngressClass and set a default. `mk+`
- [ ] **112. Create an Ingress Resource** : Configure an Ingress rule to route HTTP traffic to a backend Service. `mk+`
- [ ] **113. Configure Ingress Path Routing** : Route `/api` and `/web` requests to different backend Services. `mk+`
- [ ] **114. Configure Ingress Host Routing** : Route requests for two hostnames to different applications. `mk+`
- [ ] **115. Configure Ingress TLS** : Create a self-signed TLS Secret and terminate HTTPS at the Ingress. `mk+`
- [ ] **116. Ingress Path Rewrite** : Rewrite request paths using controller annotations and verify with curl. `mk+`
- [ ] **117. Troubleshoot Ingress** : Identify why an Ingress returns a 404 or 503 response. `mk+`
- [ ] **118. Configure Gateway API Resources** : Install the Gateway API CRDs and a controller, then create GatewayClass, Gateway and HTTPRoute to route HTTP traffic. `mk+`
- [ ] **119. HTTPRoute Traffic Splitting** : Split traffic 80/20 between two backend Services with weighted `backendRefs`. `mk+`
- [ ] **120. Migrate an Ingress to Gateway API** : Translate an existing Ingress into a Gateway and HTTPRoute and verify identical behaviour. `mk+`

# Domain 4: Storage (10%)

*Focus: PV, PVC, StorageClass, volumes, StatefulSets*

## PersistentVolumes, PVCs and StorageClasses

- [ ] **121. Create a PersistentVolume** : Create a PV with a specified capacity and access mode. `mk`
- [ ] **122. Create a PersistentVolumeClaim** : Create a PVC requesting a specified storage capacity. `mk`
- [ ] **123. Bind a PVC to a PV** : Match storage properties so a PVC binds to the intended PV. `mk`
- [ ] **124. Troubleshoot Pending PVC** : Investigate why a PVC remains Pending. `mk`
- [ ] **125. Configure StorageClass** : Create a StorageClass with a specified provisioner and reclaim policy. `mk`
- [ ] **126. Dynamic Volume Provisioning** : Create a PVC using a StorageClass and verify a volume is dynamically provisioned. `mk`
- [ ] **127. Change the Default StorageClass** : Move the default StorageClass annotation from one class to another and verify a PVC without a class uses it. `mk`
- [ ] **128. Expand a PVC** : Enable `allowVolumeExpansion`, increase a PVC's size and verify it inside the Pod. `mk`
- [ ] **129. Local PV with Node Affinity** : Create a `local` PV with `nodeAffinity` and a `WaitForFirstConsumer` StorageClass. `mk`
- [ ] **130. Inspect CSI Objects** : List CSIDrivers, CSINodes and the CSI Pods in `kube-system` and explain how they relate to a PVC. `mk`

## Volumes in Pods

- [ ] **131. Configure Persistent Volume Mounting** : Mount a PVC inside an application container at `/data`. `mk`
- [ ] **132. Share Storage Between Containers** : Mount the same volume into two containers in one Pod. `mk`
- [ ] **133. Configure emptyDir** : Create a Pod with an emptyDir volume shared by its containers. `mk`
- [ ] **134. Configure HostPath** : Mount a directory from the node filesystem into a Pod. `mk`
- [ ] **135. Configure ReadOnly Volume** : Mount a persistent volume as read-only inside a container. `mk`

## Reclaim policy and stateful storage

- [ ] **136. Reclaim Policy** : Change a PV reclaim policy from Delete to Retain. `mk`
- [ ] **137. Recover Retained Storage** : Reclaim a Released PV and make it available for a new PVC (clear the `claimRef`). `mk`
- [ ] **138. Configure StatefulSet Storage** : Create a StatefulSet with a `volumeClaimTemplate`. `mk`
- [ ] **139. StatefulSet Scaling and PVC Retention** : Scale a StatefulSet down and up and observe PVC behaviour; set `persistentVolumeClaimRetentionPolicy`. `mk`
- [ ] **140. Troubleshoot Volume Mounting** : Diagnose a Pod that cannot mount its PVC because of storage configuration problems. `mk`

# Domain 5: Troubleshooting (30%)

*Focus: incident diagnosis, logs, nodes, control plane, networking. Find the root cause, fix it, then verify recovery.*

## Pod and container troubleshooting

- [ ] **141. CrashLoopBackOff** : Diagnose a Pod that repeatedly crashes using `logs --previous` and events. `mk`
- [ ] **142. ImagePullBackOff** : Fix a Pod that cannot pull its container image. `mk`
- [ ] **143. ErrImagePull** : Identify an incorrect image name or tag and correct it. `mk`
- [ ] **144. Private Registry Pull Failure** : Fix a Pod that fails to pull from a private registry by adding an `imagePullSecret`. `mk`
- [ ] **145. Pending Pod: Insufficient Resources** : Diagnose a Pod stuck Pending because of insufficient CPU or memory. `mk`
- [ ] **146. FailedScheduling: Selector or Affinity Mismatch** : Find why a Pod is unschedulable due to a `nodeSelector` or affinity rule and fix it. `mk`
- [ ] **147. OOMKilled Container** : Investigate a container terminated for exceeding its memory limit. `mk`
- [ ] **148. Container Exits Immediately** : Diagnose a container whose main process exits right after starting. `mk`
- [ ] **149. CreateContainerConfigError** : Fix a Pod referencing a missing ConfigMap key or Secret. `mk`
- [ ] **150. Failed Liveness Probe** : Fix a Pod that is repeatedly restarted by a failing liveness probe. `mk`
- [ ] **151. Failed Readiness Probe** : Investigate why a running Pod is not receiving traffic. `mk`
- [ ] **152. Init Container Failure** : Diagnose an application Pod blocked because its init container cannot complete. `mk`
- [ ] **153. Incorrect Command or Arguments** : Fix a Pod with an incorrect container command or arguments. `mk`
- [ ] **154. Pod Stuck Terminating** : Investigate a Pod that will not delete (finalizers, node state) and remove it safely. `mk`
- [ ] **155. Evicted Pods** : Explain why Pods were evicted (ephemeral storage or node pressure) and prevent recurrence. `mk`
- [ ] **156. Debug with an Ephemeral Container** : Use `kubectl debug` to attach a debug container to a Pod whose image has no shell. `mk`

## Node and control plane troubleshooting

- [ ] **157. Node NotReady** : Diagnose a worker node showing NotReady. `kubeadm`
- [ ] **158. Kubelet Failure** : Investigate a stopped kubelet using `systemctl status` and `journalctl -u kubelet`. `kubeadm`
- [ ] **159. Container Runtime Failure** : Diagnose a node that cannot communicate with its container runtime. `kubeadm`
- [ ] **160. DiskPressure** : Identify why a node has entered DiskPressure and resolve the storage issue. `kubeadm`
- [ ] **161. MemoryPressure** : Diagnose memory pressure on a worker node. `kubeadm`
- [ ] **162. PIDPressure** : Investigate excessive process usage on a node. `kubeadm`
- [ ] **163. Scheduler Failure** : Diagnose why new Pods are not being scheduled. `kubeadm`
- [ ] **164. API Server Unavailable** : Investigate why the API Server is not responding (use `crictl` and kubelet logs when kubectl is down). `kubeadm`
- [ ] **165. Controller Manager Failure** : Diagnose a controller manager that is not functioning correctly. `kubeadm`
- [ ] **166. etcd Health Failure** : Investigate an unhealthy etcd instance and verify its health. `kubeadm`
- [ ] **167. Node NotReady: CNI Not Initialized** : Fix a node that is NotReady because the CNI plugin is missing or misconfigured. `kubeadm`
- [ ] **168. Kubelet Misconfiguration** : Fix a kubelet that fails because of a wrong kubeconfig path, certificate path or cgroup driver mismatch. `kubeadm`
- [ ] **169. Expired Control Plane Certificates** : Recover a cluster whose certificates have expired. `kubeadm`
- [ ] **170. API Server Manifest Typo** : Repair a kube-apiserver static Pod manifest with a bad flag or wrong etcd URL. `kubeadm`
- [ ] **171. Scheduler Manifest Misconfiguration** : Repair a kube-scheduler manifest with a wrong kubeconfig path or flag. `kubeadm`
- [ ] **172. etcd Restore Data-dir Mismatch** : Fix an etcd that does not start after a restore because the manifest still points to the old data directory. `kubeadm`
- [ ] **173. Worker Join Failure** : Diagnose a node that cannot join (expired token, wrong CA hash or blocked API port). `kubeadm`
- [ ] **174. kubectl Connection Refused** : Fix `connection refused` or `Unauthorized` errors caused by a wrong kubeconfig server, port, user or context. `mk`
- [ ] **175. Unreachable Node Eviction Behaviour** : Observe what happens to Pods on an unreachable node and tune `tolerationSeconds`. `kubeadm`

## Networking and service troubleshooting

- [ ] **176. Service Has No Endpoints** : Diagnose a Service with no ready backend endpoints. `mk`
- [ ] **177. Pod-to-Pod Network Failure** : Investigate why Pods on different nodes cannot communicate. `kubeadm`
- [ ] **178. DNS Failure** : Diagnose a Pod unable to resolve Kubernetes Service names. `mk`
- [ ] **179. NetworkPolicy Blocking Traffic** : Identify and fix a NetworkPolicy that blocks application communication. `mk+`
- [ ] **180. NodePort Unreachable** : Investigate why an application cannot be accessed through its NodePort. `mk`
- [ ] **181. Ingress Backend Failure** : Diagnose an Ingress that cannot connect to its backend Service. `mk+`
- [ ] **182. CoreDNS Failure** : Investigate CoreDNS Pods that are failing or restarting. `mk`
- [ ] **183. ClusterIP Unreachable: kube-proxy** : Diagnose a Service whose ClusterIP does not respond because kube-proxy is unhealthy or misconfigured. `kubeadm`
- [ ] **184. Pods Cannot Reach the Internet** : Diagnose failing external access (CoreDNS upstream forwarders, egress policy or node routing). `mk`
- [ ] **185. CoreDNS ConfigMap Error** : Repair a CoreDNS Corefile with a syntax error or forwarding loop. `mk`
- [ ] **186. HTTPRoute Not Accepted** : Read Gateway and HTTPRoute status conditions and fix a `parentRefs` or backend reference problem. `mk+`

## Configuration, platform and capstone troubleshooting

- [ ] **187. ConfigMap Not Applied** : Diagnose why an application is not receiving updated configuration. `mk`
- [ ] **188. Secret Mount Failure** : Fix a Pod that cannot mount a Secret volume. `mk`
- [ ] **189. RBAC Forbidden Error** : Diagnose a `Forbidden` response when a ServiceAccount lists Pods. `mk`
- [ ] **190. PVC Mount Failure** : Diagnose a Pod stuck in ContainerCreating because its volume cannot be mounted. `mk`
- [ ] **191. Deployment Rollout Failure** : Investigate a Deployment that cannot complete its rollout. `mk`
- [ ] **192. HPA Not Scaling** : Diagnose why an HPA cannot scale despite high CPU utilization. `mk+`
- [ ] **193. Metrics Not Available** : Fix `kubectl top` errors and an HPA showing `<unknown>` by repairing metrics-server. `mk+`
- [ ] **194. Pod Scheduling Blocked by Taints** : Identify why a Pod cannot be scheduled due to node taints and correct the configuration. `mk`
- [ ] **195. ResourceQuota or LimitRange Rejection** : Diagnose Pods or Deployments that fail to create with `exceeded quota` or `maximum cpu` errors. `mk`
- [ ] **196. Namespace Stuck Terminating** : Find the remaining resources or finalizers that block namespace deletion and resolve them. `mk`
- [ ] **197. Failed Helm Release** : Recover a release stuck in `failed` or `pending-upgrade` using `helm history` and `rollback`. `mk`
- [ ] **198. Kustomize Build Error** : Fix a kustomization with a wrong path, bad patch target or missing resource. `mk`
- [ ] **199. Job and CronJob Failures** : Diagnose a Job that hits `backoffLimit` and a CronJob that never runs (schedule, `suspend`, deadline). `mk`
- [ ] **200. Full Application Failure Investigation (Capstone)** : Given a failing e-commerce app, check Pod health, Service selectors, EndpointSlices, DNS, NetworkPolicy, resources and backend connectivity. Identify the root cause and restore service. `mk+`

# How to practise

| Phase | Scenarios | Target time |
|---|---|---|
| 1. Foundations | 1-50 and 51-80 | 6-10 min each |
| 2. Networking and storage | 81-140 | 6-10 min each |
| 3. Troubleshooting | 141-200 | 8-12 min each |
| 4. Mock exams | randomised, see below | 120 min per set |

Time budget: 120 minutes over 15 to 20 tasks is roughly 6 to 8 minutes per task, so anything you cannot do in about 8 minutes needs more repetition.

## Suggested 8-week plan

| Week | Focus |
|---|---|
| 1 | Domain 1: kubeadm, upgrades, etcd backup/restore, certificates |
| 2 | Domain 1: RBAC, kubeconfig, Helm, Kustomize, CRDs |
| 3 | Domain 2: Workloads and scheduling |
| 4 | Domain 3: Services, DNS, NetworkPolicy |
| 5 | Domain 3: Ingress and Gateway API, then Domain 4: Storage |
| 6-7 | Domain 5: Troubleshooting (break things on purpose, then fix them) |
| 8 | Full timed mock exams, then the killer.sh simulator sessions included with the exam purchase |

## Mock exam generator

A 17-task set that mirrors the weights (4 / 3 / 3 / 2 / 5):

```bash
{ shuf -i 1-50 -n 4; shuf -i 51-80 -n 3; shuf -i 81-120 -n 3; shuf -i 121-140 -n 2; shuf -i 141-200 -n 5; } | sort -n
```

Set a 120-minute timer, use only kubernetes.io documentation, and score yourself with partial credit.

## Exam-speed setup

Check what the exam shell already provides, then set up anything missing:

```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
source <(kubectl completion bash)
complete -o default -F __start_kubectl k
# ~/.vimrc
set tabstop=2 shiftwidth=2 expandtab
```

- Run the `kubectl config use-context <name>` command given at the top of every task before you start.
- Generate YAML with `$do` instead of writing it from scratch.
- Use `kubectl explain <resource>.spec --recursive` rather than memorising fields.
- Skip a stuck task, come back later, and keep partial credit.
- Always verify the result (`get`, `describe`, `curl`, `auth can-i`).

## Essential commands

```bash
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl logs <pod-name> [-c <container>] [--previous]
kubectl get nodes -o wide
kubectl get svc,endpointslices -A      # Endpoints is deprecated in recent versions
kubectl get pv,pvc -A
kubectl get deploy,rs,ds,sts -A
kubectl explain pod.spec
kubectl apply -f file.yaml
kubectl edit deployment <name>
kubectl auth can-i --list --as system:serviceaccount:<ns>:<sa>
kubectl top nodes; kubectl top pods
kubectl debug node/<node> -it --image=busybox
systemctl status kubelet; journalctl -u kubelet -f
crictl ps -a; crictl logs <id>
ETCDCTL_API=3 etcdctl snapshot save <file> --endpoints=... --cacert=... --cert=... --key=...
```

## Repo layout suggestion

```
kubevista/
  CKA-200-practical-scenarios.md   # this file
  solutions/
    01-cluster-architecture.md
    02-workloads-scheduling.md
    03-services-networking.md
    04-storage.md
    05-troubleshooting.md
  notes/mistakes-and-commands.md
```

Keep a README of the commands you used and the mistakes you made. For troubleshooting, always record the **root cause** and how you **verified recovery**.



**taint**
A taint is a marker you put on a node that Restrict Pods from running on a Node
By default, the scheduler will not place a pod on a tainted node unless that pod has a matching toleration.

**Toleration**
Toleration – Allow a Pod to use the tainted Node



**Three types of taint effects**

This is important for production Kubernetes.

| Effect             | Meaning                                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `NoSchedule`       | New Pods without matching toleration cannot be scheduled on the Node.                                                 |
| `PreferNoSchedule` | Kubernetes tries to avoid scheduling Pods without matching toleration, but may still schedule them.                   |
| `NoExecute`        | Pods without matching toleration are evicted from the Node; new Pods without toleration are also not scheduled there. |

##### Taint vs Toleration

| Taint                                    | Toleration                              |
| ---------------------------------------- | --------------------------------------- |
| Applied to a Node                        | Applied to a Pod                        |
| Restricts scheduling                     | Allows a Pod to tolerate a taint        |
| Defines the restriction                  | Matches the restriction                 |
| Example: `dedicated=database:NoSchedule` | Matches `dedicated=database:NoSchedule` |

**Important:** Toleration does not force a Pod to run on a particular Node. To select a particular Node, use `nodeSelector` or node affinity along with tolerations.



### If we have taint and toleration then why do we need nodeselector

Let's say I have a Kubernetes cluster with three worker nodes:
- Node 1: General application workloads.
- Node 2: General application workloads.
- Node 3: Dedicated for database workloads.
Now, I want my database Pod to run only on Node 3, and I don't want other application Pods to run on Node 3.

First, I apply a taint on Node 3:
kubectl taint nodes node-3 dedicated=database:NoSchedule
This tells Kubernetes not to schedule Pods on Node 3 unless they have a matching toleration.

Next, I add a matching toleration to my database Pod. This allows the database Pod to run on Node 3.

But there is one problem: toleration only gives permission. It doesn't guarantee that the database Pod will run on Node 3. Kubernetes can still schedule it on Node 1 or Node 2.

So, I use nodeSelector. I label Node 3:
kubectl label nodes node-3 app=database
Then I add this to my database Pod specification:
nodeSelector:
  app: database
Now Kubernetes knows that the database Pod should run only on Node 3.


**nodeSelector** (simplest)
Pod runs only on nodes with a matching label.
```yaml
nodeSelector:
  disktype: ssd
```

** Node affinity** (nodeSelector with more power)
Supports operators (`In`, `NotIn`, `Exists`) and soft preferences.
- `requiredDuringSchedulingIgnoredDuringExecution`: hard rule
- `preferredDuringSchedulingIgnoredDuringExecution`: soft rule

**3. Pod affinity / anti-affinity**
Schedules a pod based on where *other pods* are running.
- Affinity: place this pod near pods with label X (e.g., app next to its cache).
- Anti-affinity: keep replicas on different nodes or zones, so one node failure doesn't kill all of them. This is the most common one in production.

**4. Topology spread constraints**
Spreads pods evenly across zones or nodes. It's cleaner than anti-affinity for HA.
```yaml
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule
  labelSelector:
    matchLabels:
      app: myapp
```

**5. PriorityClass**
Decides which pods win when the cluster is full. A higher-priority pod can preempt (evict) lower-priority ones.

**6. Node operations (related commands)**
- `kubectl cordon <node>`: stop new pods from scheduling on it
- `kubectl drain <node>`: cordon and evict existing pods (used before maintenance or upgrades)

**How they fit together**

| Control | Direction | Works on |
|---|---|---|
| Taint + toleration | Repels pods from a node | Node-side rule |
| nodeSelector / node affinity | Attracts pod to nodes | Pod-side rule |
| Pod affinity / anti-affinity | Attracts or repels based on other pods | Pod-side rule |
| Topology spread | Distributes evenly | Pod-side rule |




### What is CloudNativePG?
CloudNativePG is an open-source Kubernetes operator used to deploy and manage PostgreSQL databases inside a Kubernetes cluster.

It helps automate the lifecycle of PostgreSQL, including database deployment, replication, high availability, failover, and database management.

Instead of manually managing PostgreSQL instances and replication configurations, we can define the desired database cluster configuration, and the operator takes care of maintaining that state.

For example, you can have:
- One primary PostgreSQL instance that handles write operations.
- One or more replica instances that maintain replicated data and can support read-only workloads.
- The operator monitors and manages the cluster, including failover when the primary becomes unavailable.

### What is the difference between a StatefulSet and Deployment?
Both Deployment and StatefulSet are Kubernetes workload controllers, but they are designed for different types of applications.

A Deployment is generally used for stateless applications, where all replicas are interchangeable. For example, if we have three replicas of a frontend application, any replica can handle an incoming request. If one Pod fails, Kubernetes can create another replica without needing to maintain its previous identity.

A StatefulSet is used for stateful applications, where Pods need stable identities and persistent storage associations. For example, databases such as PostgreSQL or MongoDB require data to be maintained even when Pods are recreated.

StatefulSet provides stable Pod names, predictable creation order, and stable storage associations through PersistentVolumeClaims.

So, the main difference is that Deployment manages interchangeable replicas, whereas StatefulSet is designed for workloads that require stable identity and storage.


### How does Kubernetes provide persistent storage?
Kubernetes provides persistent storage using PersistentVolumes, PersistentVolumeClaims, and StorageClasses.

A PersistentVolume, or PV, represents the actual storage resource available to the cluster, whereas a PersistentVolumeClaim, or PVC, is a request made by an application for storage.




### kind: gateway

Gateway API is the next-generation alternative to Kubernetes Ingress. Its main advantage is that it separates infrastructure configuration from application routing. The Gateway manages how traffic enters the cluster, such as listeners, ports, and TLS, while HTTPRoute manages where that traffic should go, such as routing requests to specific Services. This allows platform and application teams to manage their responsibilities independently. Gateway API also supports more protocols, including HTTP, HTTPS, gRPC, TCP, UDP, and TLS, and provides richer standardized traffic-management features than traditional Ingress.

So the key idea is:

Gateway API separates the infrastructure/listener configuration from application routing, allowing them to be managed independently.

For example:

Platform team → manages Gateway (ports, TLS, load balancer, listeners)
Application team → manages HTTPRoute (host/path → service)


#### Ingress vs Gateway API

| Feature | Kubernetes Ingress | Kubernetes Gateway API |
|---|---|---|
| Purpose | Exposes HTTP/HTTPS services outside the cluster. | Provides a modern, flexible way to expose and route traffic. |
| API Resource | `Ingress` | `Gateway`, `HTTPRoute`, `GRPCRoute`, `TCPRoute`, etc. |
| Responsibility | Listener and routing configuration are combined. | Infrastructure/listener and application routing are separated. |
| Protocols | Primarily HTTP/HTTPS. | HTTP, HTTPS, gRPC, TCP, UDP, and TLS. |
| Routing | Host-based and path-based routing. | Richer host, path, header, method, and traffic-routing capabilities. |
| Traffic Splitting | Usually controller-specific annotations. | Standardized support for weighted traffic splitting. |
| TLS | Supported. | Supported with more flexible listener configuration. |
| Team Management | Harder to separate infrastructure and application ownership. | Platform team can manage `Gateway`; application teams can manage `HTTPRoute`. |
| Configuration | Often relies on controller-specific annotations for advanced features. | Provides standardized Kubernetes resources for advanced features. |
| Extensibility | Limited compared with Gateway API. | Designed to be extensible with additional Route types and policies. |
| Complexity | Simpler for basic HTTP/HTTPS applications. | More resources, but better suited for complex environments. |
| Best Use Case | Simple HTTP/HTTPS service exposure. | Large, multi-team, multi-protocol, and advanced traffic-management environments. |





### etcd
etcdctl is the official command-line client for interacting with etcd

#### How to Migration ETCD from one point to other 
For an etcd migration, I first take a snapshot using etcdctl snapshot save. I then check the snapshot using etcdutl snapshot status and note its revision. After restoring the snapshot into the new etcd cluster, I run etcdctl endpoint hashkv --rev=<snapshot-revision> against both the old and new etcd. I compare the hash and make sure the hash revision is the same. If the hashes match at the same revision, the KV state matches at that migration point. Finally, for Kubernetes, I validate the restored cluster through the Kubernetes API before completing the cutover


#### Take dump of etcd 
```
etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-migration.db
```

get backup revision version :
```
etcdutl snapshot status /backup/etcd-migration.db -w table
```



#### Restore 
```
etcdutl snapshot restore /backup/etcd-migration.db \
  --data-dir=/var/lib/etcd-new
```

```
kubectl run new-etcd \
  --image=registry.k8s.io/etcd:3.7.0-0 \
  --command -- \
  etcd \
  --name=new-etcd \
  --data-dir=/var/lib/etcd-new \
  --listen-client-urls=http://0.0.0.0:32379 \
  --advertise-client-urls=http://new-etcd:32379
```


### Verification 
After Restore run below command which basically gives hash of particular revision version
and compare command output old etcd vs new etcd


```
etcdctl \
  --endpoints=https://etcd-host:2379 \
  --cacert=/path/to/new/ca.crt \
  --cert=/path/to/new/client.crt \
  --key=/path/to/new/client.key \
  endpoint hashkv \
  --rev=4529 \
  -w table
```


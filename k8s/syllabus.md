



# **Your 4-day production Kubernetes plan**

# **8 hours**

4 DAYS × 2 HOURS PER DAY

**Day 1**

Application deployment

**Day 2**

Troubleshooting

**Day 3**

Availability and releases

**Day 4**

Security and monitoring

## **Day 1 — Production application deployment**


Priority 1

2 HOURS

**Objective:** Deploy an application with production-oriented configurations.

Use a Java Spring Boot application.


| Time        | Task                                                     |
| ----------- | -------------------------------------------------------- |
| 0–20 min    | Check cluster, nodes, namespaces and available resources |
| 20–45 min   | Create namespace and deploy Java application             |
| 45–65 min   | Configure ConfigMap and Secrets                          |
| 65–85 min   | Configure readiness, liveness and startup probes         |
| 85–105 min  | Configure CPU/memory requests and limits                 |
| 105–120 min | Verify deployment and application connectivity           |

**Hands-on tasks**

1. Create a `production` namespace.
2. Deploy your application with 3 replicas.
3. Configure ConfigMap for application configuration.
4. Configure Secret for sensitive values.
5. Configure all three probes.
6. Set CPU and memory requests/limits.
7. Verify all Pods and application connectivity.

Commands you should practise:

```bash
kubectl get nodes
kubectl get pods -n production
kubectl describe pod <pod-name> -n production
kubectl logs <pod-name> -n production
kubectl get svc -n production
kubectl get events -n production
```

**End-of-day deliverable:** A running application with three replicas and proper health checks, configuration and resource management.

## **Day 2 — Production troubleshooting**



Priority 1

2 HOURS



**Objective:** Become comfortable investigating production failures.

This is probably the most valuable day.

Today, don't just deploy applications. Break them intentionally and fix them.

[techopsexamples.com](https://www.techopsexamples.com/p/understanding-kubernetes-crashloopbackoff?utm_source=chatgpt.com)

| Time        | Task                                              |
| ----------- | ------------------------------------------------- |
| 0–20 min    | Simulate ImagePullBackOff                         |
| 20–40 min   | Simulate CrashLoopBackOff                         |
| 40–60 min   | Simulate OOMKilled                                |
| 60–80 min   | Simulate readiness probe failure                  |
| 80–100 min  | Troubleshoot Service connectivity                 |
| 100–120 min | Investigate node conditions and Kubernetes events |

**Your practical exercises**

| Scenario          | How to create the problem              | What to investigate            |
| ----------------- | -------------------------------------- | ------------------------------ |
| ImagePullBackOff  | Use an invalid image tag               | Image and registry             |
| CrashLoopBackOff  | Deploy an invalid startup command      | Container logs                 |
| OOMKilled         | Set a low memory limit and exceed it   | Memory usage and limits        |
| Readiness failure | Configure an incorrect health endpoint | Probe configuration            |
| Service failure   | Configure an incorrect selector        | Service endpoints              |
| Node issue        | Inspect or safely cordon a worker      | Node conditions and scheduling |

Useful commands:

```bash
kubectl get pods -A

kubectl describe pod <pod-name>

kubectl logs <pod-name> --previous

kubectl get events --sort-by=.lastTimestamp

kubectl get svc,endpoints -n production

kubectl top pods -n production

kubectl describe node <node-name>
```

**End-of-day deliverable:** You should be able to investigate a failing application systematically rather than randomly changing Kubernetes configurations.

Important: Don't deliberately break a shared or real production cluster. Use your own lab cluster.

## **Day 3 — High availability and production releases**


Priority 1
2 HOURS

**Objective:** Deploy application updates without unnecessarily disrupting users.


| Time        | Task                              |
| ----------- | --------------------------------- |
| 0–25 min    | Configure rolling update strategy |
| 25–45 min   | Deploy a new application version  |
| 45–60 min   | Practise rollback                 |
| 60–80 min   | Configure PodDisruptionBudget     |
| 80–100 min  | Practise node cordon and drain    |
| 100–120 min | Configure HPA and test scaling    |

**Practical tasks**

1. Deploy version 1 of your application.
2. Update it to version 2.
3. Monitor the rollout.
4. Introduce a faulty version and roll back.
5. Configure PDB.
6. Configure Pod anti-affinity or topology spread constraints.
7. Cordon and drain a worker node.
8. Configure HPA.

Commands:

```bash
kubectl rollout status deployment/my-app

kubectl rollout history deployment/my-app

kubectl rollout undo deployment/my-app

kubectl get pdb -n production

kubectl cordon <node-name>

kubectl drain <node-name> --ignore-daemonsets

kubectl uncordon <node-name>

kubectl get hpa -n production
```

**Important:** Test node draining only if you have enough healthy worker capacity. Check your PDB and available replicas first. Don't use `--force` or delete unmanaged Pods just to make the exercise pass.

**End-of-day deliverable:** You should understand how to deploy new versions, recover from failed releases and perform controlled node maintenance.

## **Day 4 — Production security, monitoring and recovery**



Priority 1
2 HOURS


**Objective:** Understand the operational responsibilities beyond application deployment.


| Time        | Task                                                   |
| ----------- | ------------------------------------------------------ |
| 0–25 min    | Configure RBAC                                         |
| 25–45 min   | Configure SecurityContext                              |
| 45–65 min   | Configure NetworkPolicy                                |
| 65–90 min   | Set up or inspect Prometheus and Grafana               |
| 90–105 min  | Configure an actionable alert                          |
| 105–120 min | Practise backup planning and write an incident runbook |

**Practical tasks**

1. Create a service account.
2. Create a Role that allows viewing Pods in a namespace.
3. Bind that Role to the service account.
4. Run a container as a non-root user.
5. Configure a NetworkPolicy to restrict unwanted traffic.
6. Inspect CPU, memory, Pod restarts and node health in Grafana.
7. Create an alert for excessive restarts or unavailable replicas.
8. Document how you would recover application configuration and persistent data.

For monitoring, use the Prometheus/Grafana setup you already know, if available. Don't waste your limited time reinstalling an entire monitoring stack.

**End-of-day deliverable:** A secured application with basic monitoring, alerting and a documented recovery approach.

# **5. Your final 4-day checklist**

Use this to track your progress.

**Your practical progress**

# **0/24**

**Day 1 — Deployment**

0 of 6 completed

Create production namespace

Deploy Java application with 3 replicas

Configure ConfigMap and Secrets

Configure readiness, liveness and startup probes

Configure CPU and memory requests/limits

Verify application connectivity

**Day 2 — Troubleshooting**

0 of 6 completed

Resolve ImagePullBackOff

Resolve CrashLoopBackOff

Investigate OOMKilled

Troubleshoot readiness probe failure

Troubleshoot Service and endpoint failure

Investigate node health and events

**Day 3 — Reliability**

0 of 6 completed

Perform rolling update

Perform application rollback

Configure PodDisruptionBudget

Configure Pod anti-affinity or topology spread

Perform cordon and drain

Configure and test HPA

**Day 4 — Operations**

0 of 6 completed

Configure namespace-level RBAC

Run container as non-root

Configure NetworkPolicy

Inspect Prometheus/Grafana metrics

Configure actionable alert

Document backup and incident recovery

Reset checklist

# **6. What I deliberately excluded from these 4 days**

These are important, but I wouldn't prioritize them in your first eight hours:

- Advanced etcd administration and disaster recovery.
- Full Kubernetes cluster version upgrades.
- Kyverno / OPA Gatekeeper.
- Advanced CNI troubleshooting.
- Karpenter and advanced node autoscaling.
- Multi-cluster management.
- Advanced service mesh with Istio.
- Cross-region disaster recovery.

We can cover these in a second learning cycle.

# **7. One important recommendation**

I want you to follow one rule throughout these four days:

**Don't just make something work. Understand how you would operate it in production.**

For every exercise, answer these four questions:

1. What am I configuring?
2. Why does a production environment need it?
3. What can go wrong?
4. How do I troubleshoot and recover?

Also, keep a small record of the commands, symptoms, root causes and fixes. That will become your personal Kubernetes operations handbook.

**Let's start with Day 1.** Use your existing cluster rather than provisioning another one. Our first task should be to deploy a Java application into a dedicated `production` namespace with three replicas, configuration, health checks and resource limits.
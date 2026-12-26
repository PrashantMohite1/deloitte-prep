## Strategy to study our apm tools 

Don't try to become an expert in all three platforms within 12 days.

Your objective should be:

- Understand APM architecture and concepts.
- Be able to install an APM agent.
- Know how to monitor a Java application.
- Investigate transactions, errors and distributed traces.
- Know the important terminology and navigation in all three platforms.
- Be comfortable explaining how you would troubleshoot application performance issues.

Tools to learn :- AppDynamics, Dynatrace, New Relic

My recommendation is to learn all three, but start with New Relic, then Dynatrace, and finally AppDynamics.

How should we practise these tools?
building one common practical project and integrating all three APM tools into it, one at a time.



## **APM study plan**

Suggested schedule · approximately 1–2 hours per day

1. **Days 1–2: APM fundamentals**
   - Understand APM architecture.
   - Learn agents and instrumentation.
   - Understand transactions, traces and spans.
   - Learn p95/p99, throughput and error rate.
   - Understand service maps and JVM monitoring.

   Foundation
2. **Days 3–5: New Relic**
   - Create a free account.
   - Install the Java APM agent.
   - Monitor a Java application.
   - Explore transactions and distributed traces.
   - Investigate slow API requests.
   - Write basic NRQL queries.
   - Configure alerts.

   Hands-on practice
3. **Days 6–8: Dynatrace**
   - Explore the Playground.
   - Understand OneAgent.
   - Explore service topology and traces.
   - Learn the Dynatrace dashboard.
   - Practise DQL.
   - Use the 15-day private trial to monitor your own Java application.

   Hands-on practice
4. **Days 9–10: AppDynamics**
   - Create a SaaS trial.
   - Install Application Agent.
   - Understand Business Applications.
   - Explore Business Transactions.
   - Investigate Transaction Snapshots.
   - Understand Tiers and Nodes.

   Hands-on practice
5. **Days 11–12: Troubleshooting and interview preparation**
   - Investigate a slow application.
   - Find a database bottleneck.
   - Investigate application errors.
   - Compare the three platforms.
   - Practise explaining real incidents.
---
### Where to start 

#### **A. APM fundamentals – learn these first**

These are must-know topics for an APM/Observability engineer.

| Topic                       | What you need to understand                                    |
| --------------------------- | -------------------------------------------------------------- |
| Application instrumentation | How an APM agent collects application data                     |
| Transactions                | How an individual user request is monitored                    |
| Distributed tracing         | How one request travels across multiple services               |
| Traces and spans            | How the individual operations inside a request are represented |
| Service maps                | How application services communicate                           |
| Response time               | Average, p50, p95 and p99 latency                              |
| Throughput                  | Requests per second or minute                                  |
| Error rate                  | Failed requests compared with total requests                   |
| Code-level diagnostics      | Identifying slow methods and code bottlenecks                  |
| JVM monitoring              | Heap, garbage collection, threads and memory                   |
| Database monitoring         | Slow queries and database wait times                           |
| Log correlation             | Connecting application logs with traces                        |
| Alerting                    | Detecting application performance problems                     |

Pay special attention to **distributed tracing**.

For example:

**A distributed trace**

Example request: Place an order

1. **API Gateway**

   Receives the HTTP request
2. **Order Service**

   Validates the order
3. **Payment Service**

   Processes payment
4. **Database**

   Stores the order

**Trace**

Entire request journey

**Span**

One operation within the journey

A trace can contain multiple spans. Each span represents an operation, with information such as its duration, service, parent relationship and status.


#### **B. Learn the important concepts of each platform**

This is where you need product-specific knowledge.


**AppDynamics**

AppDynamics focuses heavily on business transactions and their performance across application tiers.

Learn these terms:

| Topic                 | Meaning                                            |
| --------------------- | -------------------------------------------------- |
| Controller            | Central monitoring interface                       |
| Business Application  | Application being monitored                        |
| Business Transactions | End-to-end user-request processing                 |
| Tiers and Nodes       | Application components and instances               |
| Application Agent     | Instruments application code                       |
| Machine Agent         | Collects machine-level metrics                     |
| Transaction Snapshots | Detailed information about individual transactions |
| Flow Map              | Visualizes communication between components        |
| Health Rules          | Defines performance-health conditions              |


  **Dynatrace**

  Dynatrace is particularly useful to learn automatic application discovery, service topology and distributed tracing.

Learn these terms:

| Topic        | Meaning                                          |
| ------------ | ------------------------------------------------ |
| OneAgent     | Main monitoring agent                            |
| Smartscape   | Technology and dependency topology               |
| PurePath     | Distributed tracing technology                   |
| Davis AI     | AI-powered observability and root-cause analysis |
| Grail        | Dynatrace data lakehouse                         |
| DQL          | Dynatrace Query Language                         |
| Service Flow | Visualizes service interactions                  |
| Problems     | Detected application and infrastructure issues   |



  **New Relic**

  New Relic is a good platform to learn metrics, application transactions, distributed traces and querying telemetry.

Learn these terms:

| Topic                     | Meaning                                         |
| ------------------------- | ----------------------------------------------- |
| APM Agent                 | Collects application performance data           |
| APM Entity                | Represents the monitored application or service |
| Transactions              | Individual application operations               |
| Distributed Tracing       | Request journey across services                 |
| Errors Inbox              | Investigating application errors                |
| NRQL                      | New Relic Query Language                        |
| Infrastructure Monitoring | Host and infrastructure monitoring              |
| Alerts                    | Performance and availability notifications      |




### What APM Actually does?

You already know traditional monitoring.

Think about the difference using a simple Java application.

Suppose you have this architecture:

**User sends an API request** - POST /api/orders

**Java Spring Boot application** - Order service

**PostgreSQL** - Database queries

**Inventory API** - Downstream service

Imagine your users complain that the application is slow.

Here is what different monitoring solutions tell you:

| Tool       | What you can investigate                                                                                              |
| ---------- | --------------------------------------------------------------------------------------------------------------------- |
| Prometheus | CPU, memory, request metrics, latency                                                                                 |
| Grafana    | Visualize metrics and dashboards                                                                                      |
| Loki       | Application logs and errors                                                                                           |
| APM tools  | Which API is slow, which method is consuming time, which database query is slow, and where a request is getting stuck |

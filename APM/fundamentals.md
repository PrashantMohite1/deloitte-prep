
### SLI, SLO, SLA, and Error Budget


> SLI, SLO, SLA, and Error Budget are SRE concepts used to manage application reliability.
>
> SLI is the actual metric we measure, such as availability, latency, or error rate.
>
> SLO is the internal reliability target we want to achieve, such as 99.9% availability.
>
> SLA is the formal agreement with customers that defines the promised service level and consequences if we fail to meet it.
>
> Error Budget is the amount of unreliability we can tolerate while meeting our SLO. For example, with a 99.9% availability SLO, we have a 0.1% error budget. If we exhaust this budget, we prioritize reliability improvements over risky feature releases.




### must-know topics for an APM/Observability engineer.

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



### Monitoring vs Observability vs APM

### What is difference between Monitoring, Observability and APM (application performance monitoring)

- Monitoring: Tells you what is happening in your system.
- Observability: Helps you understand why it is happening.
- APM: Focuses specifically on understanding application performance and behaviour.

Monitoring : means continuously collecting and observing predefined metrics to check the health and performance of your infrastructure and applications.

Monitoring Tells you what is happening in your system.

Observability : 
Here, you are not just detecting an issue. You are investigating the underlying reason using metrics, logs and traces.

Observability has a broader scope. It helps us understand the overall behaviour of an application and its underlying infrastructure by correlating metrics, logs, traces and other telemetry data.

APM : 
APM focuses specifically on application performance. It helps us monitor API response times, transaction performance, error rates and dependencies between microservices.


##### If you already have an observability setup, why would you need an APM tool?

Actually, I don't consider APM and observability as completely separate solutions. APM is one of the capabilities within a broader observability strategy.

For example, with Prometheus, Grafana, OpenTelemetry, Loki and Tempo, we can monitor application metrics, collect logs and perform distributed tracing without necessarily using a commercial APM platform.

However, tools such as Dynatrace, AppDynamics and New Relic provide many of these capabilities in an integrated platform, along with features like automatic instrumentation, service dependency mapping, transaction analysis and code-level profiling.

So, the decision to invest in a commercial APM tool depends on the application's complexity, troubleshooting requirements, engineering effort and operational costs.

If our existing observability stack provides sufficient visibility, I would avoid introducing another tool unnecessarily. But if a commercial APM solution significantly improves troubleshooting speed and reduces operational overhead, I would consider it.






### How APM works internally.
Lesson 3: How does APM work internally?
This is a very important concept.

Let's say you have a Java Spring Boot application running inside a Docker container on an EC2 instance.

How does an APM platform know what's happening inside your Java application?

The answer is: APM Agent.

An agent is a software component that runs alongside or inside the monitored application environment and collects application performance information.

For example, you install the New Relic Java agent with your application.

The agent can collect:
- API response times.
- Database query duration.
- Application errors.
- JVM memory information.
- Method-level performance information, where supported.
It then sends telemetry to the APM platform.


**Typical architecture** 
```
APM Agent installed on application instance --> APM data collector/ ingestion --> APM Platform --> Dashboards and investigation
```

### What is instrumentation?
Instrumentation means adding the ability to observe what your application is doing.

```
For example, consider a Java application with this method:
public void createOrder() {
    validateOrder();
    processPayment();
    saveOrder();
}
```

Without instrumentation, you might only know that the complete API took 5 seconds.
With suitable APM instrumentation, the tool can help you see:

### Important types of telemetry 
**1. Metrics**
Metrics are numerical measurements collected over time.
ex- cpu utilization, memory utilization, API response time, Request per min, Error rate. 

**2. Traces**
A trace represents the complete journey of one request through an application or multiple services.

one complete request = one trace 
for ex- if let say - amazone order place service - 
order request - so in that what ever request flow comes in such as requesting other to check product availbility, check customer info , checking database. so now this complete one request flow called trace. 

**3. Spans**
A span represents one individual operation within a trace.

For example:
- API Gateway processing = one span.
- Order Service processing = another span.
- Payment Service processing = another span.
- Database query = another span.

Easy way to remember:

Trace = Full journey.
Span = One step within that journey.

**4. Logs**
Logs are timestamped records of events generated by your application.


Quick revision

Metrics - How much? How often?
Logs	- What happened?
Traces	- Where did the request go?
Spans	- How long did each operation take?


**Three important performance metrics**

1. Latency
Latency means the time taken to complete a request.

Example:
A user clicks the Place Order button.
The application responds after 2 seconds.
Latency = 2 seconds.

2. Throughput
Throughput means the number of requests your application processes during a given period.

Example:
Your application processes 1,000 requests per minute.
Throughput = 1,000 requests/minute.

3. Error rate
Error rate means the percentage of requests that fail.

Example:
Your application receives 1,000 requests.



### What are p50, p95 and p99?
Let's say 100 users send requests to your application.
Their response times are different.

Some requests finish in 100 ms, others in 300 ms, and some take 5 seconds.

Average response time alone may hide the slow requests.

Percentiles help.
Percentile	Meaning
p50	50% of requests completed within this time
p95	95% of requests completed within this time
p99	99% of requests completed within this time
Example:
- p50 = 200 ms
- p95 = 800 ms
- p99 = 2,000 ms
This means 95% of requests completed in 800 ms or less, while 5% took longer.

Interview tip: p95 and p99 help identify poor experiences affecting slower requests, even when average response time looks healthy.



### Automatic vs Manual Instrumentation

Automatic instrumentation uses an APM agent to capture supported application operations such as HTTP requests and database calls without requiring extensive code changes. Manual instrumentation involves adding custom instrumentation to measure specific business operations

A. Automatic instrumentation
Imagine you have a Java Spring Boot application.

You install an APM Java agent.

For example, with a Java application:
```
java -javaagent:/opt/newrelic/newrelic.jar \
     -jar application.jar

```
What does -javaagent do?

It tells the Java Virtual Machine (JVM) to load the agent when starting the application.

The agent can use Java instrumentation and bytecode transformation to observe supported framework and library operations.

For example, it may automatically monitor:
- HTTP requests.
- Spring MVC controllers.
- JDBC database calls.
- Supported HTTP client calls.
- Exceptions.
You generally don't need to modify every controller or database method yourself



B. Manual instrumentation
Now imagine you have a custom business method:
```
public void processCustomerOrder() {

    validateCustomer();

    calculateDiscount();

    processPayment();

    sendConfirmationEmail();
}
```

You want to know exactly how much time calculateDiscount() takes.

Your APM agent might not automatically create a useful separate span for this custom business operation.

You can add manual instrumentation using the monitoring platform's API or an OpenTelemetry API.

Conceptually:
```
startSpan("calculateDiscount");

calculateDiscount();

endSpan();
```

This is simplified pseudocode, not a complete implementation.

You are telling the monitoring system:

"Start measuring this operation and record its execution time."

### DIstributed tracing 
Distributed tracing tracks a single request as it travels across multiple services.


### Trace ID, Span ID and Parent Span ID
The important relationship is:
- Trace ID = Identifies the complete request.
- Span ID = Identifies an individual operation.
- Parent Span ID = Identifies the operation that started the child operation.



### What is context propagation?

This is where the previous concepts become practical.
Imagine Order Service sends an HTTP request to Payment Service.
How will Payment Service know that this request belongs to the same distributed trace?
The answer is context propagation.

It means passing trace information from one service to another.

For example:
Order Service sends an HTTP request with a tracing header.

Imp point: 
If trace context is not propagated correctly, the APM platform may show separate traces instead of one connected distributed trace. This can happen with unsupported instrumentation or asynchronous messaging when context isn't carried across the boundary.



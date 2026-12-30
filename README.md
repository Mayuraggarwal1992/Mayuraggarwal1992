# Mayur Aggarwal

I'm a **Senior Technical Solution Engineer at Databricks**. I work with enterprise teams on how they design and run data platforms, from governing access with Unity Catalog to keeping Spark jobs and streaming pipelines reliable as data volumes grow.

I started my career over 12 years ago at Accenture, working hands-on with AWS infrastructure, networking, security and automation. At NCR, I expanded into Azure and GCP, working across cloud infrastructure, data engineering and distributed systems. My work ranged from configuring load balancers and managing containerized workloads with Docker and Kubernetes to building data pipelines with Databricks and designing machine learning platforms.

I also led the development of a real-time rules engine for proactive incident detection and built a product on top of Google Chronicle SIEM to extend its threat detection and predictive analytics capabilities for SOC teams.

At Deloitte, I built the Databricks backend for compliance monitoring and took an audit reporting platform from the first requirements discussion through production deployment. I also worked on AI red teaming, testing how applications behaved when users tried to get around their guardrails.

## Open source contributions

### [Delta Sharing · Python connector](https://github.com/delta-io/delta-sharing/pull/1035) · Merged

A server can return HTTP 200 and still fail halfway through sending a response. In the Python connector, that could leave users looking at a JSON parsing error with no clue what went wrong on the server.

I added support for `EndStreamAction` to table queries and change feeds. When the server promises an end marker, the connector checks for it, surfaces the server's error message and retries interrupted responses and transient failures.

### [Microsoft PyRIT · Generic HTTP target](https://github.com/microsoft/PyRIT/pull/390)

I wanted to red-team an application through the same API its users call, including any guardrails in the request path. I built an HTTP target that lets testers specify the request body, where to insert the prompt and where to read the answer in the JSON response. That lets teams test different applications without writing a Python integration for each one.

The [PyRIT maintainers](https://github.com/microsoft/PyRIT/pull/390#issuecomment-2383438054) incorporated my work into their own HTTP target proposal.

## Projects

### [Rolling transaction counts with Spark Structured Streaming](https://github.com/Mayuraggarwal1992/Spark-Structured-Streaming-Notes/tree/main/custom_state)

How can one more purchase bring a customer's five-minute transaction count down from five to three? In this example, three earlier payments age out just as the new one arrives.

I used six payments to compare tumbling, sliding and session windows with a fraud check that looks back five minutes from each customer's latest payment. The walkthrough follows the same customer across three micro-batches and shows why Spark needs to remember payment times and amounts to calculate the next total.

### [Retail financial events on Databricks](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events)

Finance wants daily net sales by region. The website and marketplace can both report the same sale, a store can resend a receipt, and a refund can arrive before the sale it belongs to.

I built a reproducible project with **Lakeflow Spark Declarative Pipelines** and synthetic orders. I started by [writing down the reporting rules](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/docs/requirements.md), then used them to decide which parts of the pipeline needed to revisit earlier decisions.

- **Streaming tables** normalize three source formats and check each delivery. A refund with no amount goes to quarantine with a reason. A valid refund whose sale hasn't arrived stays available for matching.
- **Materialized views** identify retries by source event ID and use a shared business event ID to choose the authoritative copy of a sale. They match refunds to sales and apply the current region mapping to historical results.

Two scenarios show why that split matters. When a $60 sale arrives after its $20 refund, one new delivery makes both events reportable, adding $40 to net sales in total. When a store's region is corrected, $50 moves from West to Central without a new order.

The [Spark query profile walkthrough](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/performance/README.md) traces why the audit view read 16 rows to produce six decisions.


[Connect on LinkedIn](https://www.linkedin.com/in/mayur-aggarwal-ab81a4126/)

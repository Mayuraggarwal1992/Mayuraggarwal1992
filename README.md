# Mayur Aggarwal

I'm a **Senior Technical Solution Engineer at Databricks**. I work with enterprise teams on how they design and run data platforms, from governing access with Unity Catalog to keeping Spark jobs and streaming pipelines reliable as data volumes grow.

My 12+ years in cloud and data engineering began with automating AWS infrastructure at Accenture. At NCR, I led the development of a rules engine that turned early signs of device failure into service tickets. I also built ML pipelines on Google Cloud to detect threats and monitor model drift.

At Deloitte, I built the Databricks backend for continuous compliance monitoring and took an audit reporting platform from the first requirements discussion through production deployment. I used Delta Sharing to give teams governed access to audit data. I also worked on AI red teaming, testing how applications behaved when users tried to get around their guardrails.

## Open source contributions

### [Delta Sharing · Python connector](https://github.com/delta-io/delta-sharing/pull/1035) · Merged

A server can return HTTP 200 and still fail halfway through sending a response. In the Python connector, that could leave users looking at a JSON parsing error with no clue what went wrong on the server.

I added support for `EndStreamAction` to table queries and change feeds. When the server promises an end marker, the connector checks for it, surfaces the server's error message and retries interrupted responses and transient failures.

### [Microsoft PyRIT · Generic HTTP target](https://github.com/microsoft/PyRIT/pull/390)

I wanted to red-team an application through the same API its users call, including any guardrails in the request path. I built an HTTP target that lets testers specify the request body, where to insert the prompt and where to read the answer in the JSON response. That lets teams test different applications without writing a Python integration for each one.

The [PyRIT maintainers](https://github.com/microsoft/PyRIT/pull/390#issuecomment-2383438054) incorporated my work into their own HTTP target proposal.

## Projects

### [Retail financial events on Databricks](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events)

Finance wants daily net sales by region. The website and marketplace can both report the same sale, a store can resend a receipt, and a refund can arrive before the sale it belongs to.

I built a reproducible project with **Lakeflow Spark Declarative Pipelines** and synthetic orders. I started by [writing down the reporting rules](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/docs/requirements.md), then used them to decide which parts of the pipeline needed to revisit earlier decisions.

- **Streaming tables** normalize three source formats and check each delivery. A refund with no amount goes to quarantine with a reason. A valid refund whose sale hasn't arrived stays available for matching.
- **Materialized views** identify retries by source event ID and use a shared business event ID to choose the authoritative copy of a sale. They match refunds to sales and apply the current region mapping to historical results.

Two scenarios show why that split matters. When a $60 sale arrives after its $20 refund, one new delivery makes both events reportable, adding $40 to net sales in total. When a store's region is corrected, $50 moves from West to Central without a new order.

The [Spark query profile walkthrough](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/performance/README.md) traces why the audit view read 16 rows to produce six decisions.

### [Stateful processing in Spark Structured Streaming](https://github.com/Mayuraggarwal1992/Spark-Structured-Streaming-Notes)

I built a PySpark example that counts each user's transactions over a rolling five-minute window. It follows per-user state across micro-batches to show what Spark keeps, what changes when another transaction arrives and when old entries expire.

[Connect on LinkedIn](https://www.linkedin.com/in/mayur-aggarwal-ab81a4126/)

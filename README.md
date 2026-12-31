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

### [Custom state in PySpark Structured Streaming](https://github.com/Mayuraggarwal1992/Spark-Structured-Streaming-Notes)

I started with a question that comes up in fraud detection. When a customer makes a payment at 10:07:50, how many payments have they made since 10:02:50, including this one?

I first tried to answer that with Spark’s built-in windows. Tumbling and sliding windows follow a schedule, and session windows group payments by gaps in activity. I needed the five minutes to end at each customer’s latest payment, so I used PySpark’s `applyInPandasWithState` to keep a recent payment history for each customer.

I also wanted to see what Spark was actually keeping between batches. In the [executed Databricks notebook](https://github.com/Mayuraggarwal1992/Spark-Structured-Streaming-Notes/blob/main/custom_state/rolling_payments_processed.ipynb), I compare the input, the running count and the contents of the state store batch by batch. You can see why three payments disappear while Spark reports zero keys removed, and what finally causes Spark to remove the customer’s entire entry.

### [Retail financial events on Databricks](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events)

I built a pipeline to calculate daily net sales by region from website orders, store receipts and marketplace exports. The first [reporting decision](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/docs/requirements.md) was what to count. Two systems can report the same sale, but a partial refund on that order is a separate financial event.

What happens if the refund arrives first? I used **Lakeflow Spark Declarative Pipelines** to explore where streaming tables and materialized views fit. Streaming tables capture and validate each delivery. A materialized view can match a pending refund to its sale when the sale finally arrives.

You can follow a $20 refund through [batches 5A and 5B](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/scenarios/README.md) and see why the arrival of a $60 sale increases net sales by just $40.

[Connect on LinkedIn](https://www.linkedin.com/in/mayur-aggarwal-ab81a4126/)

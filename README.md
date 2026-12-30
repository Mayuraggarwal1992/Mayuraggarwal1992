# Mayur Aggarwal

I'm a **Senior Technical Solution Engineer at Databricks**. I help engineering teams diagnose slow Spark jobs and recover unreliable streaming workloads. That often means following a query from its execution plan down to a skewed partition, or figuring out what a stream will remember when it restarts.

I've spent **12+ years** working across cloud infrastructure, data engineering and platform architecture. I use this space to explore design decisions with small, reproducible examples.

## Two questions behind my projects

**[What happens when the refund arrives before the sale?](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events)**

I built a retail reporting pipeline with Lakeflow Spark Declarative Pipelines and synthetic data. In one scenario, a single new delivery makes two financial events reportable. In another, a region correction moves $50 between regions without a single new order. The [query profile walkthrough](https://github.com/Mayuraggarwal1992/databricks-retail-financial-events/blob/main/performance/README.md) traces how Spark produced six audit decisions from four scans.

**[What should a streaming query remember about each user?](https://github.com/Mayuraggarwal1992/Spark-Structured-Streaming-Notes)**

My PySpark example counts transactions over a rolling five-minute window. I walk through how each user's state is read, updated and expired across micro-batches.

## Earlier work

- **Deloitte · Databricks Architect** — Designed and delivered data platforms for compliance monitoring and audit reporting, with governed access through Delta Sharing.
- **NCR · Cloud & Data Architect** — Led development of an event rule engine that turned device signals into service incidents. I also built machine learning workflows on Google Cloud.
- **Accenture · Cloud Engineer** — Automated AWS operations with Python and Boto3 and standardized deployments with Docker.

[Connect on LinkedIn](https://www.linkedin.com/in/mayur-aggarwal-ab81a4126/)

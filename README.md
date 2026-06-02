# Enterprise Cloud Deployment Strategy & Big Data Infrastructure

## Abstract
This project establishes a resilient cloud migration blueprint and a practical proof-of-concept deployment plan for BriteShop, an online retail platform expanding throughout European markets[cite: 10]. The strategy replaces traditional on-premise infrastructure risks with an elastic, distributed cloud environment[cite: 10].

---

## 1. Cloud Infrastructure Justification Matrix
Cloud architecture provides significant operational advantages over on-premise setups[cite: 10]:

* **Scalability:** Automatically accommodates high-traffic concurrency spikes during peak marketing and promotional sales windows[cite: 10].
* **Cost Efficiency:** Transitions upfront capital expenses into a pay-as-you-go operational spending model[cite: 10].
* **Resilience & Availability:** Eliminates single-point-of-failure physical site events (e.g., localized fires or hardware outrages) by utilizing distributed availability zones backed by explicit SLAs[cite: 10].
* **Global Footprint:** Enables rapid, low-latency microservice deployments inside key European regions (France, Germany, UK)[cite: 10].

---

## 2. Hadoop Big Data Analytical Framework
To capture, process, and analyze vast operational transactional data, the architecture integrates a distributed Apache big data ecosystem[cite: 10]:

1. **Purchase Trend Modeling:** Aggregates massive transaction logs using **Apache Hive** and **HDFS** to isolate consumer behavior trends and power targeted marketing engines[cite: 10].
2. **Predictive Inventory Forecasting:** Processes historical metrics through **Apache Spark** engines to dynamically forecast stock requirements before seasonal sales spikes[cite: 10].
3. **Real-Time Fraud Prevention:** Employs parallel **MapReduce** routines to flag fraudulent activity patterns or identity anomalies during payment processing[cite: 10].
4. **Clickstream Analytics:** Deploys **Spark Streaming** pipelines to parse live web user interactions, tracking page views and engagement times to optimize the UI[cite: 10].

---

## 3. Practical Proof-of-Concept AWS Implementation
A live deployment model was established on Amazon Web Services (AWS) using resource boundaries that qualify for the free tier[cite: 10]:

### Implemented Cloud Components

| Component Layer | AWS Service | Technical Properties |
| :--- | :--- | :--- |
| **Web Server** | **AWS EC2** | A `t2.micro` instance running Amazon Linux 2023 with an Apache HTTP server (`httpd`)[cite: 10]. Security groups limit entry to ports 80 (HTTP) and 22 (SSH)[cite: 10]. |
| **Transactional Database** | **AWS RDS** | A managed MySQL 8.0 instance (`db.t3.micro`) hosting the database `briteshopdb`[cite: 10]. Inbound traffic access is restricted to port 3306, accepting queries exclusively from the web server's security group[cite: 10]. |
| **Object Storage** | **AWS S3** | A structured public bucket (`briteshop-product-images-raiyan`) configured to serve asset media via static web engine URLs, rendering a responsive product catalog grid[cite: 10]. |

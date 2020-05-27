Historically, most of Snowplow’s Open Source estate was hosted within this single monorepository, holding the whole history of changes back to inception in 2012.  In order to become more flexible and be able to release more regularly, we have since split the monorepository into individual repositories, each containing code for a single application. 

One of the benefits of the monorepository and the 'big bang' releases was compatibility assurance.  To continue to provide this assurance following our final umbrella release of R119, we have created the below.  This matrix will continue to be updated with the latest versions of each component that are compatible with one another and which we recommend deploying.   

## AWS

| | [Stream Collector ](https://github.com/snowplow/stream-collector) | [Stream Enrich](https://github.com/snowplow/stream-enrich) | [ElasticSearch Loader](https://github.com/snowplow/snowplow-elasticsearch-loader) | [S3 Loader](https://github.com/snowplow/snowplow-s3-loader) | [EMR ETL Runner](https://github.com/snowplow/emr-etl-runner) | [RDB Loader](https://github.com/snowplow/snowplow-rdb-loader) | [Snowflake Loader](https://github.com/snowplow-incubator/snowplow-snowflake-loader) | 
|-| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Latest compatible versions | v1.0.1 | v1.1.0 | [v0.12.0](https://github.com/snowplow/snowplow-elasticsearch-loader/releases/tag/0.12.0) | [v0.7.0](https://github.com/snowplow/snowplow-s3-loader/releases/tag/0.7.0) | v0.37.0 | [R32](https://github.com/snowplow/snowplow-rdb-loader/releases/tag/r32) | [v0.6.0](https://github.com/snowplow-incubator/snowplow-snowflake-loader/releases/tag/0.6.0)|
| [R119](https://github.com/snowplow/snowplow/releases/tag/r119-tycho-magnetic-anomaly-two) | v1.0.1 | v1.1.0 | [v0.12.0](https://github.com/snowplow/snowplow-elasticsearch-loader/releases/tag/0.12.0) | [v0.7.0](https://github.com/snowplow/snowplow-s3-loader/releases/tag/0.7.0) | v0.37.0 | [R32](https://github.com/snowplow/snowplow-rdb-loader/releases/tag/r32) |[v0.6.0](https://github.com/snowplow-incubator/snowplow-snowflake-loader/releases/tag/0.6.0) |


## GCP

| | [Stream Collector ](https://github.com/snowplow/stream-collector) | [Beam Enrich](https://github.com/snowplow/beam-enrich) | [GCS Loader](https://github.com/snowplow-incubator/snowplow-google-cloud-storage-loader) | [BigQuery Loader](https://github.com/snowplow-incubator/snowplow-bigquery-loader) |
|-| :---: | :---: | :---: | :---: |
| Latest compatible versions | v1.0.1 | [v.1.2.0](https://github.com/snowplow/beam-enrich/releases/tag/1.2.0) | [v0.3.1](https://github.com/snowplow-incubator/snowplow-google-cloud-storage-loader/releases/tag/0.3.1) | [v0.5.0](https://github.com/snowplow-incubator/snowplow-bigquery-loader/releases/tag/0.5.0) |
| [R119](https://github.com/snowplow/snowplow/releases/tag/r119-tycho-magnetic-anomaly-two) | v1.0.1 | [v.1.2.0](https://github.com/snowplow/beam-enrich/releases/tag/1.2.0) | [v0.3.1](https://github.com/snowplow-incubator/snowplow-google-cloud-storage-loader/releases/tag/0.3.1) | [v0.5.0](https://github.com/snowplow-incubator/snowplow-bigquery-loader/releases/tag/0.5.0) |



<a name="top" />

[HOME](Home) » [SNOWPLOW SETUP GUIDE](Setting-up-Snowplow) » Step 1: Setup a Collector

[[https://d3i6fms1cm1j0i.cloudfront.net/github-wiki/images/snowplow-architecture-2-collectors.png]]

The Snowplow collector receives data from Snowplow trackers and logs that data to S3 for storage and further processing. Setting up a collector is the first step in the Snowplow setup process.

1. [Choose a Collector](#choose)
2. [Setup a Collector](#setup)

<a name="choose" />

## 1. Choose a Collector 

There are currently three collectors available. However, we strongly urge new users to setup our fully featured, production and supported Scala Stream collector:

| **Collector**                                  | **Description**                                     | **Status**       |
|:-----------------------------------------------|:----------------------------------------------------|:-----------------|
| [Scala Stream Collector][scala-stream-collector]        | A Scala-based collector that enables user tracking across domains. Powered by Amazon Kinesis | Production-ready |
| [Cloudfront Collector][cloudfront-collector]  | A simple, robust and scalable collector powered by AWS Cloudfront | [Deprecated](https://discourse.snowplowanalytics.com/t/deprecation-notice-clojure-collector-and-spark-enrich/3443) |
| [Clojure Collector][clojure-collector]        | A Clojure-based collector that enables user tracking across domains. Powered by Amazon Elastic Beanstalk | [Deprecated](https://discourse.snowplowanalytics.com/t/deprecation-notice-clojure-collector-and-spark-enrich/3443) |


<a name="setup" />

## 2. Setup your Collector

1. [Setup the Cloudfront Collector now!][cloudfront-collector]
2. [Setup the Clojure Collector now!][clojure-collector]
3. [Setup the Scala Stream Collector now!][scala-stream-collector]

Setup your collector? Then proceed to [step 2: setup a tracker][tracker-setup].

[Return to the setup guide][setup-guide].

[cloudfront-collector]: Setting-up-the-Cloudfront-collector
[clojure-collector]: Setting-up-the-Clojure-collector
[scala-stream-collector]: Setting-up-the-Scala-Stream-Collector
[setup-guide]: Setting-up-Snowplow
[tracker-setup]: Setting-up-Snowplow#wiki-step2
[emretlrunner]: Setting-up-Snowplow#wiki-step3

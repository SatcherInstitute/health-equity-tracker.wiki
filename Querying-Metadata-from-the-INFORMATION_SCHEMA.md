Note: During development, this is currently in the `temporary-sandbox-290223` project in a dataset called `metadata_catalog`. This will be rolled into the overall environment and will be deployed in production, but for the time being this is where the working copy is.

BigQuery's [`INFORMATION_SCHEMA`](https://cloud.google.com/bigquery/docs/information-schema-intro) are a set of views that come by default at the dataset level. It includes views that provide all metadata around objects such as jobs, tables, and columns. This includes its structure, labels, descriptions, and any other metadata that surrounds them. By default these are provided as separate views. The following is a list of what's included:
* Dataset metadata
* Job metadata
* Job timeline metadata
* Reservation metadata
* Streaming metadata
* Routine metadata
* Table metadata
* View metadata

For example, to get table metadata for the New York Times COVID-19 dataset, you can run ```SELECT * FROM `bigquery-public-data.covid19_nyt.INFORMATION_SCHEMA.TABLES`;```
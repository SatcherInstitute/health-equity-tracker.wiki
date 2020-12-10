Note: During development, this is currently in the `temporary-sandbox-290223` project in a dataset called `metadata_catalog`. This will be rolled into the overall environment and will be deployed in production, but for the time being this is where the working copy is.

## I'm in a rush, just tell me how to get the metadata.
### Regenerating the metadata.
If the structure has changed (i.e. a table has been added, description has been changed, a label was added, etc.), be sure to run the following to re-create the metadata table:

```CALL `temporary-sandbox-290223.metadata_catalog.generateMetadataAll`("metadata_catalog");```

That should take roughly a minute.

### Querying the table.
To query the table, run this:

```SELECT * FROM `temporary-sandbox-290223.metadata_catalog.metadata_all`;```

Both of these can be run from the [BigQuery Console](https://console.cloud.google.com/bigquery).

## Okay, I have a little more time, what's actually going on here?
### Getting this to work within a dataset.
BigQuery's [`INFORMATION_SCHEMA`](https://cloud.google.com/bigquery/docs/information-schema-intro) are a set of views that come by default at the dataset level. It includes views that provide all metadata around objects such as jobs, tables, and columns. This includes its structure, labels, descriptions, and any other metadata that surrounds them. By default these are provided as separate views. The following is a list of what's included:
* Dataset metadata
* Job metadata
* Job timeline metadata
* Reservation metadata
* Streaming metadata
* Routine metadata
* Table metadata
* View metadata

For example, to get table metadata for the New York Times COVID-19 dataset, you can run from the [BigQuery Console](https://console.cloud.google.com/bigquery):

```SELECT * FROM `bigquery-public-data.covid19_nyt.INFORMATION_SCHEMA.TABLES`;``` 

![](https://github.com/SatcherInstitute/wiki-images/blob/main/querying-data-from-the-information_schema/1_information_schema_tables.png?raw=true)

As another example, if you wanted to get the column information for the `mask_use_by_county` table in that dataset, you can run:

```SELECT * FROM `bigquery-public-data.covid19_nyt.INFORMATION_SCHEMA.COLUMNS` WHERE table_name = 'mask_use_by_county';```

![](https://github.com/SatcherInstitute/wiki-images/blob/main/querying-data-from-the-information_schema/2_information_schema_columns.png)

What we're able to do is join three of these views to get a holistic view of each table, its metadata, and the metadata of each column. The tables we are joining are:

* [`INFORMATION_SCHEMA.TABLES`](https://cloud.google.com/bigquery/docs/information-schema-tables#tables_view): This gets us a list of all tables in a given dataset, and lets us know what type it is (table/view).
* [`INFORMATION_SCHEMA.TABLE_OPTIONS`](https://cloud.google.com/bigquery/docs/information-schema-tables#table_options_view): This view gets us more detailed metadata for a given table in a dataset. The table descriptions and any key/value labels will be found in here.
* [`INFORMATION_SCHEMA.COLUMN_FIELD_PATHS`](https://cloud.google.com/bigquery/docs/information-schema-tables#column_field_paths_view): This gets us the column names, the column types, and any column descriptions that have been declared. This differs from the [`COLUMNS`](https://cloud.google.com/bigquery/docs/information-schema-tables#columns_view) view in that `COLUMNS` will give you more high level metadata on the column itself, but if you have nested `STRUCT` columns, it won't unpack those and you won't have visibility. The `COLUMN_FIELD_PATHS` view has that full structure.

We can use these to create a view that joins all this together, and produce a queryable view that lists all the tables in a dataset, and its column level metadata all in a single nested row. You can find an example of that [here](https://medium.com/google-cloud/bigtips-information-schema-views-in-bigquery-2f0781766bb4) ([Full SQL](https://github.com/slagathorr/bigquery-tools/blob/main/information-schema-tools/show-table-and-column-details.sql)).

### Wait, there's multiple datasets, though.
The challenge here is that this only works within the context of an individual dataset. You will always be querying `somedataset.INFORMATION_SCHEMA.chooseyourview` and there isn't an easy intuitive way to query for all datasets in a project. This is where [BigQuery Scripting and Procedures](https://cloud.google.com/blog/products/data-analytics/command-and-control-now-easier-in-bigquery-with-scripting-and-stored-procedures) come in.

What scripting allows us to do is use string functions to dynamically construct a SQL query and execute it. This means that if we have an array of `STRING` objects of dataset names, we can dynamically generate our metadata query with what's in the array. We can use the `INFORMATION_SCHEMA.SCHEMATA` view to generate this. This view is a project-level view which simply lists out all the datasets within that project. You can take a look at what that looks like by running the following:

```SELECT * FROM `INFORMATION_SCHEMA.SCHEMATA`;```

![](https://github.com/SatcherInstitute/wiki-images/blob/main/querying-data-from-the-information_schema/3_information_schema_schemata.png?raw=true)

What's neat is we can just use this view to populate an array with the dataset names:

```
DECLARE schema_list ARRAY<STRING>;
SET
    schema_list = (
    SELECT
      ARRAY_AGG(schema_name)
    FROM
      INFORMATION_SCHEMA.SCHEMATA);
  SELECT
    schema_list;
```

And then we can create a script that iterates through that. So the psudeocode would generally look like:

```
CREATE OR REPLACE metadata_results_table;
DECLARE schema_list ARRAY<STRING>;
SET schema_list = LIST OF BIGQUERY DATASETS;
FOR x IN schema_list
DO
  CREATE QUERY JOINING TABLES, TABLE_OPTIONS, COLUMN_FIELD_PATHS FOR DATASET x
  INSERT RESULT INTO metadata_results_table;
END
```

And that's really what the `generateMetadataAll` stored procedure does. So when you call the function with ```CALL `temporary-sandbox-290223.metadata_catalog.generateMetadataAll`("metadata_catalog");``` it will replace the table `metadata_catalog.metadata_all` and populate it with the table/column metadata for all tables and datasets in its project.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/querying-data-from-the-information_schema/4_procedure_call.png?raw=true)

You can then query it, export it, or do as you wish with this! If you want to see the inner code for that particular script, you can look at it [here](https://console.cloud.google.com/bigquery?project=temporary-sandbox-290223&p=temporary-sandbox-290223&d=metadata_catalog&r=generateMetadataAll&page=routine). A writeup on how the stored procedure works is [here](https://briansuk.medium.com/bigtips-information-schema-views-in-bigquery-part-2-with-extra-scripts-and-procedures-53893203e35).
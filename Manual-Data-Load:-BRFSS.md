# BRFSS Data

This will be going over the manual parsing process of the [Behavioral Risk Factor Surveillance System (BRFSS) Data published by the CDC](https://www.cdc.gov/brfss/). This is a telephone survey conducted annually across all 50 states in the United States, and usually contains just under half a million survey results. The datasets are full tables which contain all the survey results. This will be covering how the 2019 data was loaded (data and related files [here](https://www.cdc.gov/brfss/annual_data/annual_2019.html)).

# 2019 Data

## Key Files

There's a few files that are important to incorporate into this:

* [2019 BRFSS Data (ASCII)](https://www.cdc.gov/brfss/annual_data/2019/files/LLCP2019ASC.zip): This is a zip file containing the raw data. It's a 66.2MB file that expands to a roughly 900MB fixed width text file.
* [2019 Combined Landline and Telephone Multiple Data Variable Layout](https://www.cdc.gov/brfss/annual_data/2019/llcp_varlayout_19_onecolumn.html): This is an HTML page that lays out the character positions for each data column.
* [2019 BRFSS Codebook](https://www.cdc.gov/brfss/annual_data/2019/pdf/codebook19_llcp-v2-508.HTML): The column names in the file are sometimes difficult to understand what they represent. The codebook lays out the column names, their readable descriptions, and the value distributions for each column's distinct values, which is helpful for data validation.

## The Raw Data

When unpacked, the zip file yields the full file which is called `LLCP2019.ASC`. This is a fixed width file with no column headers.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/1_raw_llcp_file.png?raw=true)

The first obvious challenge is that there's no column headers, which makes parsing this out a little difficult, and there's no easy to use CSV containing the column header and character positions. For this, we turn to the [variable layout site](https://www.cdc.gov/brfss/annual_data/2019/llcp_varlayout_19_onecolumn.html).

## The File Layout

In order to do any kind of processing on this, we will inevitably need the layout of the data in some sort of file. The information is stored on the [variable layout site](https://www.cdc.gov/brfss/annual_data/2019/llcp_varlayout_19_onecolumn.html) and lists out the names of the columns, their starting points, and field lengths. There wasn't really a magic way to get this into a CSV file, except to just fire up your favorite text editor, copy the contents of that table, pasting, and editing it so it's a CSV. For this particular file we've gone ahead and done that and you can use it here (TODO: URL).

Initially, we tried to run through the list of columns and parse it sequentially, one column after another using the column lengths. For example, the following is common psudeocode to parse out fixed width sequential files from a string with a single row:

```
columns = ARRAY<col_name, col_length>
fixed_width_row STRING
columns_for_this_row ARRAY
i = 0
FOR x in columns
DO
  columns_for_this_row.append(substr(fixed_width_row, i, x.col_length))
  i++
END
```

 After doing that, we ended up with columns being overwritten and parsing scripts not working because it turns out that some of the columns are overlapping. For example, take a look at the first 10 columns in the layout file:

**column_name**|**starting_col**|**col_length**
|---|---|---|
_STATE|1|2
FMONTH|17|2
IDATE|19|8
IMONTH|19|2
IDAY|21|2
IYEAR|23|4
DISPCODE|32|4
SEQNO|36|10
_PSU|36|10
CTELENM1|63|1

Just here we can see that columns `IDATE` and `IMONTH` have the same starting positions. Same with `SEQNO` and `_PSU`. This means we cannot simply iterate through the string sequentially using column lengths. We now need to iterate through the list of columns looking for each starting column position, which is what the [script](https://github.com/slagathorr/bigquery-tools/blob/main/fixed-width-parser/fw_process.py) does (TODO: URL to Python script in main repo).

## Parsing and Loading the File

To run this, use the following command:

`python3 fw_process.py ./test_data/brfss_format.csv ./test_data/LLCP2019.ASC ./test_data/LLCP2019.CSV` (or wherever the path is for your data files)

This will output a CSV file which is formatted with the column names as the header row so it can easily be loaded into the manual ingestion workflow of the HET.

## The Codebook

The data now successfully loads into BigQuery, but we encounter the next issue. The columns are still not human readable.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/2_brfss_table.png?raw=true)

This makes it so it's difficult to figure out what you want to query. The data for this is contained in the [codebook](https://www.cdc.gov/brfss/annual_data/2019/pdf/codebook19_llcp-v2-508.HTML), which provides its own challenges, mainly the fact that it's in a giant HTML page. Let's pick a column at random, `HLTHCVR1`, and walk through how to import that in.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/3_hlthcvr1.png?raw=true)
# BRFSS Data

# I'm in a rush, just tell me where to query the data
```
SELECT * FROM `temporary-sandbox-290223.brfss.brfss_llcp2019_readable`
```
# Okay, I have more time, let's talk about what this is.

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

In order to do any kind of processing on this, we will inevitably need the layout of the data in some sort of file. The information is stored on the [variable layout site](https://www.cdc.gov/brfss/annual_data/2019/llcp_varlayout_19_onecolumn.html) and lists out the names of the columns, their starting points, and field lengths. Here is the [csv](https://github.com/slagathorr/bigquery-tools/blob/70e6b7e5f783210e20f89a349c7f2cd87b7890c0/fixed-width-parser/test_data/brfss_format.csv)

NOTE: In order to easily get the table as csv you can run the following python:
```python
import pandas as pd
df = pd.read_html(r'https://www.cdc.gov/brfss/annual_data/2019/llcp_varlayout_19_onecolumn.html')[0]
df = df[['Variable Name', 'Starting Column', 'Field Length']]
df.columns = ['column_name', 'starting_col', 'col_length']
df.to_csv("brfss_format.csv", index=False)
```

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

There might be a better way to automate this, but here are the manual steps to get a column's metadata which individually is a bit more manual work, but isn't overly complicated to convert per column.

### Format in Google Sheets

Highlight the whole table, and paste the values only (CTRL+SHIFT+V) into a new tab in Google Sheets. It'll initially look like this:

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/4_codebook_to_sheets.png?raw=true)

Do some tweaking to the sheet so it looks like the folowing:

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/5_sheets_cleaned.png?raw=true)

What to Change:
* The metadata at the top of that table needs to be split into two columns (usually rows 1-9). You can get rid of the semicolon.
* In row 10 (or whichever is the row immediately in between the metadata and the values) be sure to insert a row and simply put `DATA` in it. The parsing script will be looking for this, so if it's missing it won't know where to start looking at the table rows.
* Double check the values of the table that was pasted in. Sometimes the copying and pasting doesn't break the lines properly, so you might need to manually fix that.

From here click `File -> Download -> Comma Separated Values (.csv)` to download this locally. Download the [parsing/loading script](https://github.com/slagathorr/bigquery-tools/blob/main/brfss-codebook-parser/codebook-parser.py). Move this new CSV to where the Python script lives.

Be sure to rename this to the column name. So in this instance, it will be renamed to `HLTHCVR1.csv`. Run the script with the command:

`python3 codebook-parser.py HLTHCVR1.csv`

What this script will do is parse through the CSV, create a table with the name of it as the column name, load the values, and also attach some of the description fields as labels on the BigQuery table itself.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/6_script_output.png?raw=true)

The table details will show the description has been set, and that the labels are attached.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/7_table_details.png?raw=true)

You can also see that the values with the distribution is included as well.

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/8_table_values.png?raw=true)

Once we edit the BigQuery view to include the `LEFT JOIN` for this new table (TODO: add details on view), it now appears as a new human readable column for direct viewing, while still maintaining the equivalent code for easier coding in SQL.
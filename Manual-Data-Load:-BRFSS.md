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

![](https://github.com/SatcherInstitute/wiki-images/blob/main/manual_data_load_brfss/1_raw_file.png?raw=true)
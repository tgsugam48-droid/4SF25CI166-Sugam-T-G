# 4SF25CI166-PySpark-US-Accidents

**Student name:** Sugam T G  
**USN:** 4SF25CI166

PySpark analysis of US road accidents, 2016–2023, with data quality checks and Parquet validation.

## Dataset

[Download US_Accidents_March23.csv (3.06 GB)](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true) · [View the source on Hugging Face](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/tree/main)

The original CSV is excluded from this repository. Save it outside the Git repository and set `CSV_PATH` in the notebook to its location before running the analysis.

## Parquet output

Spark wrote 128 Snappy-compressed Parquet files totaling 658,868,650 bytes. Reading them back confirmed the schema and all 7,728,394 rows.

![Executed PySpark notebook cell showing the Parquet folder, ten sample files and successful row-count verification](parquet_output.png)

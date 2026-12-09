# Assignment #6: Report

**Name: Lauren Sharpe**
**Student ID: 801371099**
**Email: lsharp22@charlotte.edu**

---

## Seed and day

Seed used for `datagen.py`: 801371099

Your day for query 3: 2026-09-30

Account used (own account on the free plan, or Learner Lab): Own account on free plan

---

## The Glue job

The two lines printed by the job on Glue (Run details, Cloudwatch logs, Output logs):

```
trips written: 60000 zone_daily rows: 750
total revenue: 1101757.05

```

![Glue run](screenshots/1_glue_run.png)
![S3 partitions](screenshots/2_s3_partitions.png)

Duration of the run, number of workers, and your estimate of what the run cost (Glue bills
per DPU-hour; a G.1X worker is 1 DPU; look up the current price for `us-east-1`):

The Glue job ran for 1 minute and 19 seconds with two G.1X workers, for a total of 2 DPUs. Using the us-east-1 rate of $0.44 per DPU-hour, I estimated the job cost as 2 × (79 ÷ 3600) × $0.44 = $.01931

In the hands-ons you started a Spark cluster with Docker before every job. What did you
have to start or manage here, and what did Glue do for you? Name one thing you give up in
exchange.
In the hands-ons, I started the Spark cluster in Docker before running a job. For this job, I uploaded the script, selected the IAM role and worker settings, and passed in the S3 paths. Glue provisioned the Spark workers, ran the job, and shut down the compute when it finished. I gave up direct control over the individual Spark worker machines.


## Catalog and Athena

![Tables](screenshots/3_tables.png)
![Query 3](screenshots/4_athena_q3.png)

Size of `raw/` and size of `processed/` in S3 (Calculate total size):

raw: 3.4 MB processed: 1.8 MB

The result of each query is in `results/`. One sentence on what each result tells you, and
its Data scanned:

- Query 1: 	Airport had the highest September revenue at $156339.96. Athena scanned 6.24 KB.
- Query 2: Card had the most trips, with 30045 trips and an average fare of $18.28 fare. Athena scanned 286.50 KB.
- Query 3: 	On September 30, 2026, South had its busiest pickup hour at 9, with 33 trips. Athena scanned 2.28 KB.

The experiment: Data scanned by the sum of fares over all trips, and by the same sum for
your day only. Explain the difference: what did the job do that makes it possible, and how
does Athena use it?

Athena scanned 269.27 KB for the sum of fares across all trips and 9.14 KB for the same query filtered to September 30, 2026. That was about 96.6% less data scanned. The Glue job wrote the trips as Parquet partitioned by pickup_date, so each date had its own S3 folder. Athena used the date filter to read only the September 30 partition. Both queries needed only the fare column.


Athena bills by data scanned. Give two reasons why these queries would cost more on the
original CSV file than on your Parquet tables.

Parquet stores data by column, so Athena can read only the columns referenced by a query. Parquet also compresses the data, which reduces the number of bytes Athena reads. The original CSV stores full rows as text, so Athena has to scan the row data even when the query uses only a few columns.

## Security

The role used `AmazonS3FullAccess`. Write the IAM policy (JSON) that would give the job only
what it needs: read `raw/`, write `processed/`, in your bucket only.

```json

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::ridecity-801301099",
      "Condition": {
        "StringLike": {
          "s3:prefix": ["raw", "raw/*", "processed", "processed/*"]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ridecity-801301099/raw/*"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject", "s3:AbortMultipartUpload"],
      "Resource": "arn:aws:s3:::ridecity-801301099/processed/*"
    }
  ]
}
```

## Cleanup

![Cleanup](screenshots/5_cleanup.png)

What you deleted, in order:
I deleted the ridecity-a6 Glue job, the ridecity-crawler crawler, and the ridecity_db database and its tables. Next, I emptied and deleted the RideCity S3 bucket and the Glue assets bucket. Finally, I deleted the ridecity-glue-role IAM role and captured the S3 bucket list after cleanup.


## Problems

Any error you hit on AWS and how you fixed it, or "none":


none
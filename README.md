# NYC Uber and Lyft Trip Duration Prediction on AWS

Predicting how long a ride will take, using 232.5 million NYC Uber and Lyft trips from 2023.

## Tools
Amazon S3, AWS CloudShell, Amazon EMR, Apache Spark (PySpark, MLlib), Python, matplotlib

## Pipeline
![AWS architecture](architecture.png)

1. Loaded 12 monthly Parquet files (5.4 GiB) into S3
2. Fixed a column type mismatch between months and merged the files
3. Removed outliers, keeping 222.8 million trips (95.8%)
4. Added borough, hour, day and month features
5. Trained and compared models on a 3% sample (4.7M training, 2.0M test trips)

## Results
| Model | RMSE (s) | MAE (s) | R² |
|---|---|---|---|
| Mean baseline | 785.3 | - | 0.000 |
| Linear Regression | 459.7 | 317.1 | 0.657 |
| Gradient-Boosted Trees | 375.7 | 247.0 | 0.771 |

The best model was off by about 4.1 minutes on average. Trip distance mattered most, then pickup hour.

![Model results](model_results.png)

## Demand and duration by hour
![Trips by hour](trips_by_hour.png)

## Limitations
- The model uses the recorded trip distance. Predicting before a ride would need an estimated distance.
- Errors are larger on long trips. Traffic and weather data might help.

## Data
[NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), High Volume For-Hire Vehicle files, 2023. Not included because of size.

## Running it
`nyc_trip_duration.ipynb` runs on an EMR cluster with a PySpark kernel. Change the `s3://` paths to your own bucket.

# Filtering criteria
<img width="1311" alt="image" src="https://github.com/user-attachments/assets/c723ca04-786a-4288-8fe2-fc5d2f68a5f3" />

# GCP Solutions
1. **Cloud SQL for PostgreSQL**
* Good performance for writes
* Good performance for reads
* Most economical

2. **AlloyDB for PostgreSQL**
* Excellent performance for writes (4x faster than standard PostgreSQL)
* Very good performance for reads
* Mid range

3. **Bigtable**
* NO triggers
* NO Cron (scheduler + function required)
* NO DB calculations
* But this is specifically optimized for timeseries workloads
* It has extremely high throughput and low latency, scales to petabytes
* Cloud Run and Cloud Function can be used to trigger actions based on changes in Bigtable

4. **Cloud Firestore**
* Has native triggers
* Has HTTP endpoint
* Quickest way to prod
  
Considering basic filtering criteria AlloyDB seems to be the winner

# Self Hosting options on GCP

1. TimescaleDB (PostgreSQL extension for timeseries data)
2. CockroachDB
3. YugabyteDB
    
Following DBs need application layer for HTTP endpoints
4. TimescaleDB (PostgreSQL extension for timeseries data)
5. CockroachDB
6. YugabyteDB
    
Following DBs have limited support for triggers
7. CockroachDB
8. YugabyteDB
Time window queries are supported in TimescaleDB + TimescaleDB is optimized for timeseries 10-100x better for timeseries.
But there would be some maintenance overhead when we consider self hosting even that needs to be considered.
Considering above points TimescaleDB seems to be the winner



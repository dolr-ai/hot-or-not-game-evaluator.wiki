### Connecting to the database using alloydb auth proxy to access the following functions
- `hot_or_not_evaluator.update_counter`
- `hot_or_not_evaluator.get_hot_or_not`

### Setup 
```python
!pip install google-cloud-alloydb-connector
!pip install pg8000
!pip install google-auth
```

```python
from datetime import datetime
from google.cloud.alloydb.connector import Connector
from google.oauth2 import service_account

project_id = "project-id"
region = "region"
cluster_id = "cluster-id"
instance_id = "instance-id"
db_name = "postgres"
db_user = "db-user"


credentials_json_fpath = 'path/to/credentials.json'

instance_connection_name = f"projects/{project_id}/locations/{region}/clusters/{cluster_id}/instances/{instance_id}"
credentials = service_account.Credentials.from_service_account_file(credentials_json_fpath)

connector = Connector(credentials=credentials)

try:
    print(f"Connecting to {instance_connection_name}...")
    conn = connector.connect(
        instance_connection_name,
        "pg8000",
        user=db_user,
        db=db_name,
        ip_type="PUBLIC",
        enable_iam_auth=True
    )
    
    print("Connection successful!")
    cursor = conn.cursor()
    current_time = datetime.now()
    cursor.execute("select hot_or_not_evaluator.get_hot_or_not('linear_decrease_like_and_watch')")
    result = cursor.fetchone()
    time_taken = datetime.now() - current_time
    current_time = datetime.now()
    cursor.execute("select hot_or_not_evaluator.update_counter('linear_decrease_like_and_watch', true, 100)")
    result = cursor.fetchone()
    time_taken_2 = datetime.now() - current_time
    current_time = datetime.now()
    cursor.execute("select hot_or_not_evaluator.get_hot_or_not('linear_decrease_like_and_watch')")
    result = cursor.fetchone()
    time_taken_3 = datetime.now() - current_time
    print("PostgreSQL version:", result[0])
    print("Time taken:", time_taken)

    
    cursor.close()
    conn.close()
    print("Connection closed.")
    
    connector.close()

except Exception as e:
    print(f"An error occurred: {e}")

```
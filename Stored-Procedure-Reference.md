# Stored procedures exposed for the frontend server function


## 1. `hot_or_not_evaluator.update_counter`

Updates video engagement metrics based on a single user interaction.

**Signature:**

```sql
hot_or_not_evaluator.update_counter(
    p_video_id VARCHAR,
    p_liked BOOLEAN,
    p_watch_percentage NUMERIC -- Expecting 0-100
)
```

**Purpose:**

Called by the frontend server function whenever a user interacts with a video. It aggregates engagement data per minute and updates various metrics, including the `ds_score` used for the "Hot or Not" calculation.

**Parameters:**

*   `p_video_id` (VARCHAR): The unique identifier of the video being interacted with.
*   `p_liked` (BOOLEAN): `TRUE` if the user liked the video during this interaction, `FALSE` otherwise.
*   `p_watch_percentage` (NUMERIC): The percentage of the video the user watched during this session (range: 0-100).


## 2. `hot_or_not_evaluator.get_hot_or_not`

Retrieves the current "Hot or Not" status for a specific video.

**Signature:**

```sql
hot_or_not_evaluator.get_hot_or_not(
    p_video_id VARCHAR
)
RETURNS BOOLEAN
```

**Purpose:**

Called by the frontend to determine if a specific video should be presented as "hot". The actual calculation is performed periodically by the backend `compute_hot_or_not` function.

**Parameters:**

*   `p_video_id` (VARCHAR): The unique identifier of the video whose status is being queried.

**Returns:**

*   `BOOLEAN`: `TRUE` if the video is currently considered "hot", `FALSE` if not. Returns `NULL` if the video doesn't have a status entry yet (e.g., it's new or hasn't been processed).

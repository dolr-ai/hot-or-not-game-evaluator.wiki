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


## 2. `hot_or_not_evaluator.get_hot_or_not` (**OLD**)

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



## 3. `hot_or_not_evaluator.get_hot_or_not_multiple_slots_v2` (**CURRENT**)

Enhanced version that retrieves "Hot or Not" status from multiple time windows.

**Signature:**

```sql
hot_or_not_evaluator.get_hot_or_not_multiple_slots_v2(
    p_video_id VARCHAR
)
RETURNS BOOLEAN
```

**Purpose:**

hot-or-not status retrieval that randomly selects from four different time windows with equal probability, providing more dynamic and temporally-aware results compared to the standard function.

**Parameters:**

*   `p_video_id` (VARCHAR): The unique identifier of the video whose status is being queried.

**Returns:**

*   `BOOLEAN`: `TRUE` if the video is considered "hot" in the randomly selected time window, `FALSE` otherwise. Randomly chooses from:
    - Current window (0 to -5 minutes)
    - 5-10 minutes ago window
    - 10-15 minutes ago window  
    - 15-20 minutes ago window

**Key Differences from `get_hot_or_not`:**
- Uses multiple time windows instead of just current status
- Provides more varied results through temporal randomization. This is a bandaid solutions against the gamers till the time we come up with a better game.
- Same schema and return type for easy migration 


## 4. `hot_or_not_evaluator.compare_videos_hot_or_not` (**CURRENT**)

Compares two videos based on their scores and returns a hot-or-not result.

**Signature:**

```sql
hot_or_not_evaluator.compare_videos_hot_or_not(
    p_current_video_id VARCHAR,
    p_prev_video_id VARCHAR DEFAULT NULL
)
RETURNS BOOLEAN
```

**Purpose:**

Provides a comparative approach to hot-or-not evaluation by comparing the reference predicted scores of two videos. This enables relative ranking between videos rather than absolute ranking with it's past.

**Parameters:**

*   `p_current_video_id` (VARCHAR): The current video to evaluate (required, cannot be NULL or empty).
*   `p_prev_video_id` (VARCHAR, optional): The previous video to compare against. If NULL or not provided, returns a random result.

**Returns:**

*   `BOOLEAN`: `TRUE` (hot) if current video's score >= previous video's score, `FALSE` (not) otherwise.


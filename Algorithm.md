The Hot or Not algorithm classifies content performance by comparing metrics across sequential time windows. It compares temporal engagement scores over two windows - the reference window (1 day) and the current window (5 minutes) to determine if the video is doing relatively better or worse than what it was doing in the past.


For a given time point t and windows of size x and y:
We have 
t -> current time
x, y -> timestamps in the past with t > x > y

1. Compare performance metrics between two sequential time windows:
   - Window 1: [t-x-y, t-x]
   - Window 2: [t-x, t]

2. Classification rule:
   - If metrics(Window 1) > metrics(Window 2): Content is classified as "Hot"
   - Otherwise: Content is classified as "Not Hot"


The engagement score is calculated by an algorithm which relies on:
- Like CTR differentials (absolute and relative)
- Watch percentage differentials (absolute and relative)


```mermaid
flowchart TD
    A[Content at time t] --> B[Define windows]
    B --> C[Window 1: t-x-y to t-x]
    B --> D[Window 2: t-x to t]
    C --> E[Calculate metrics for Window 1]
    D --> F[Calculate metrics for Window 2]
    E --> G{Window 1 metrics > Window 2 metrics?}
    F --> G
    G -->|Yes| H[Classify as HOT]
    G -->|No| I[Classify as NOT HOT]
```
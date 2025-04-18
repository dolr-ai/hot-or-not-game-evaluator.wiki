### Requirements
- **Instant** **results**
	- If the results are instantaneous, we can in theory let the game run perpetually.
- **fair** **outcome**:
	- *Balanced*: Shouldn't be one side -- users should have roughly 50-50% chance of winning and losing
	- *Predictability*: Shouldn't be very obvious that which side is going to win which might lead to one sided outcomes, still should be explainable and not be random.
	- *Profitability*: The house should always win
- **Fair outcomes can be of two types**
	- Almost fair, but are theoretically breakable ~ In certain edge cases, we might end with one sided results / users can break the algo and can always win / everyone wins.
	- Theoretically fair ~ Only breakable in one edge case where every one is voting uniformly at all interval of times, giving no signal fluctuation to bifurcate the population. We will have to call it a tie here and re-distribute the betting amount.

Conventions
S -> CTR/score => could be ds_score, could be ctr of `hot`
t -> Current timestamp
x,y -> Past timestamps with y > x (y more recent)

### Ideas
**Trying to achieve the given requirements only with the `hot or not` or `emoji` based signals. Not using any engagement metrics in order to keep it straightforward.**

>  Engagement metrics will make the prediction more subtle and skill based but won't fundamentally change the mathematics of the game. `#hot` or `#not` is just another metric like ds_score to judge the video.

> *Comparing the video with it's own history*

> Emoji can be converted into categories of binary HnT (+ve or -ve) or a Likert scale. Assuming binary signal from the user, either positive or negative

- The one with the current majority would win
	The winning `option` would be max( S${avg, emoji}$(0,t-x))
	If the winning `option` is same for both the time slot (0,t-x) and (t-x, t)
	Pros:
	- Instantaneous
	- Extremely simple to understand the implementation
	Cons:
	- Not fair -- if a video is actually hot, and everyone presses hot -- all are winners
	- Cases when there is a conflict - win by category , loose by comparison. Say there is a bad cat video performing less than average for cat segment, it'll still winning by default since cat videos will generally get liked, and a user won't dare to dislike it.
		- Niche will get down played -- If general public likes cat videos, it will always be react_love2win. There has to be a system that understand the rank order between highly liked videos and rewards the people clicks a negative signal on a seemingly positive video 

- Moving average per emoji / hot or not : Take the average click rate for an emoji  S(t-y,t-x-y) = S_prev, compare it with the current window score S(t, t-y) = S_current  and decide if the emoji is winning or not based on `S_current > S_prev ? hot_wins : hot_looses`
	Pros:
	- Instantaneous
	- Simple to understand the implementation
	- Average will fairly converge, and converging / stable metrics are always good for us. A metric which is monotonically increasing or decreasing makes it hard when the users also aligns with the monotonicity. 
	Cons:
	- Relatively more room for having fluctuations, making the winning less obvious. User will have to guess how the video is doing right now vs how it has been doing till now.
	- Is still breakable ~ A scenario where the user is constantly  having equal number of `likes / unit video watched` , and is constantly dominated by likes. If everyone is liking this video still, the moving average has the same problems like global average.
	


- What about the case when `previous time slot score == current time slot score`
	- If two time slot has same score, there are three possibilities
		- the score was increasing overall in the first slot and decreasing overall in the second slot
		- the score was decreasing overall in the first slot and increasing overall in the second slot
		- the score was overall constant in both the slots
	- Take average gradient of the first slot and average gradient of the second slot to decide the winner. 
	- If we don't find a clear winner from the historical signal with the first order differential, we go to second order and continue recursively. We are guaranteed to either get zero gradient (no clear winner or looser) or either the current slot as a winning slot or a loosing slot.
	- The same idea can be applied if we have a clear majority => If we have `#hot/#votes` <10% or >90%, check for the first order gradients. Here, stopping at first order gradient makes sense since the physical significance of second order gradient onwards is less. This would give minority a chance to win, and someone calling out on an over-rated videos will be rewarded heavily if he ends up being right about it (majority earnings goes to minority). This also reduces the reward for folks to go with majority. Say there is a cat video which a user identifies that is overrated, they will be given all the bet amount of majority folks who voted on the majority love reaction.
<img width="1050" alt="image" src="https://github.com/user-attachments/assets/f55b8164-b64a-4867-a23f-3b8209a5ca49" />

> **=> Fundamental problem with the historical checks is that the majority can win. And if a majority can win, it will be theoretically breakable.**  


*Comparing videos with other videos in it's own category*
> Assume that all the videos in a category is getting hot reaction. Instead of looking back on the history of the video and deciding whether the current batch should win or loose, we look at the videos similar to the current one.
> Let's also assume, CTR for all the videos in the category A makes the `hot` as the majority vote always. We have CTR that rank orders all the videos as S_v1(t-x), S_v2(t-x), S_v3(t-x).... 
> We further have the number of people who voted for each video -> n1, n2, n3,....
> We can calculate the cumulative distribution as -> n1, n1+n2, n1+n2+n3.... and drop a line at 45%ile 
> This will make the majority in the 55%ile lose and the majority in the 45%ile win. The majority in the top 45%ile will win at an expense of the majority in the lower 55%. The majority that won in the top %ile will get the tokens from minority in the top %ile. House can keep commission here.
> The minority in the bottom 55%ile will win, getting the bet tokens of the majority. This will make them win big.  Majority could be either `hot` or `not`, but betting against majority will give the users a higher risk with a higher reward.

Pros:
- Instantaneous
- Need to have an eye for good content within that category / good content within that creator ~ Say I like a creator, and I've been loving all the videos but I have an eye that the current video is not going to do good, I can guess that by playing a `not` . I'll win if I align with algorithm's ranking of that video with other videos by the same creator / other similar videos.

Cons: 
- Worst case scenario - 45%ile videos is considered `hot` and 55%ile videos are considered `not` by the algorithm. If all the users unanimously vote `hot` for 45%ile, and they vote `not` for 55%ile videos, there wouldn't be any cohort of users that are loosing. We will have to call this case a draw and return the bet amount saying that the bet was in-conclusive.


**Metric behaviour**
![image](https://github.com/user-attachments/assets/9ad20693-55b6-4e4f-b57f-95ef79b20650)

**Distribution of the score gradient in different windows **
<img width="1052" alt="image" src="https://github.com/user-attachments/assets/1f377130-da12-4580-a625-f90944ef661d" />

**Standard deviation of the score gradient in different windows**
<img width="1039" alt="image" src="https://github.com/user-attachments/assets/9cd6b96f-952d-4f1a-8176-6a83a89a67ac" />

**Finalised algorithm**
<img width="1039" alt="image" src="https://github.com/user-attachments/assets/8c52f51c-d6e0-46ee-9653-1f62f29d6664" />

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

Percentage difference of the raw like_ctr and watch_percentage observed over different windows 
<img width="1026" alt="image" src="https://github.com/user-attachments/assets/e017f356-4962-4573-9ebf-f34a1cf881a3" />

**Moving average - 0 order extrapolation**
<img width="1316" alt="image" src="https://github.com/user-attachments/assets/d85c7b27-aeb9-4192-a06f-862a9838c8f9" />

**Gradients - 1st order extrapolation**
<img width="1332" alt="image" src="https://github.com/user-attachments/assets/4a6ce1c9-d37d-458f-bd6f-cbed4c5d9002" />

**Acceleration - 2nd order extrapolation**
<img width="1321" alt="image" src="https://github.com/user-attachments/assets/bddc0c50-955f-4ec6-9ab6-51232c553141" />

**Physical significance of different extrapolation strategies**
<img width="1049" alt="image" src="https://github.com/user-attachments/assets/4465ef20-74e4-4120-80e1-2bbef8c07a50" />
<img width="1042" alt="image" src="https://github.com/user-attachments/assets/da29492c-3ae5-4431-9f5e-62cbf4583482" />
<img width="1045" alt="image" src="https://github.com/user-attachments/assets/530bf0c5-c588-4e19-9df0-6f5280cda0c5" />










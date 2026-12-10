# ABS Mining Results
The Automated Ball-Strike System (ABS) was introduced before the 2026 MLB season, so at the time of this project, it had been around for one full season. Before we dive into ABS mining results and how it has affected umpire calling quality, we will first learn how the challenging system works. Take the strike zone we learned about in `UmpireAnalysis`; if a batter thinks an umpire called a pitch that landed outside the strike zone a strike, they can challenge the call. If the pitcher and/or catcher thinks an umpire called a pitch that landed inside the strike zone a ball, they can challenge the call. Players can challenge the pitch by tapping the top of their heads.

### Notes
- Check `stadium_ABSaverages` to see averages of all ABS statistics for each stadium
- Check `umpire_ABSaverages` to see averages of all ABS statistics for each umpire
- `abs_games.csv` holds all games with non-null values in `Num. Challenged` (2026)

## Do more accurate/consistent umpires get challenged less?
<img width="800" height="350" alt="image" src="https://github.com/user-attachments/assets/f8fb6a12-8fbd-4223-85e2-c16bf9cc659c" />  

According to these scatter plots, the higher an umpire's accuracy/consistency, the lower the challenge rate. You can see this more clearly in the red line that spears across the graph; it also shows a much more dramatic decline in the `Accuracy vs Challenge Rate` plot, meaning accuracy correlates with challenge rate more than consistency does. To view this correlation more simply, let's take a look at the correlation matrix below:

<img width="350" height="273" alt="image" src="https://github.com/user-attachments/assets/68052104-b953-4ceb-aa51-3327fa913331" />  

A negative number in the box means the two connecting axes have a negative relationship, meaning if one increases, the other decreases. A positive number means both axes increase together, while a 1.00 means they increase or decrease at the same rate. That said, `Accuracy` and `Challenge Rate` have a more negative value (-0.54) than `Consistency` and `Challenge Rate` (-0.36), so both accuracy and consistency decrease if challenge rate increases, but accuracy does so more intensely. You can see this in the Apriori bar chart below (every `X->Y` statement on the left over a lift of 1.00 happens more often than random chance) that low and high accuracy or consistency result in a high or low challenge rate.

<img width="670" height="325" alt="image" src="https://github.com/user-attachments/assets/681d423c-0f18-4c7c-be52-c23c1fd2547d" />

## Does ABS affect umpire calling quality?
Yes, I believe ABS does affect umpire calling quality because it not only remodeled the entire strike zone, it causes umpires to call more balls.

> [!WARNING]
> THIS REPORT IS A **WORK IN PROGRESS**

# Introduction

## What are Player Rankings?

The ICC maintains and publishes a list of batting, bowling and all-rounder rankings for each format on their [Rankings Website](https://www.icc-cricket.com/rankings). Players are assigned ratings on a scale of 0 to 1000 based on their recent performances, and then ranked in decreasing order of rating. These ratings (and therefore rankings) are updated regularly: usually at least once a week per format when international cricket is played in that format. At any given time, the top 100 ranked batsmen, bowlers and all-rounders and their ratings in each format can be viewed on the rankings website.

## Background

In our report on ICC Player Rankings, we took a deep-dive into historical ratings data. We looked at how the ratings data is distributed and how it changes over time. We then identified several quirks of the algorithm that can affect players' ratings in unexpected ways. Finally, we proposed several improvements to the ratings system to make it more reliable and better adapted to the modern game.

> [!TIP]
> If you are mathematically-inclined and interested in knowing more about player ratings, we encourage you to read the [[full report on our deep-dive | A Deep‐Dive into ICC Player Rankings]].
> > We know you're reading, Mike Hussey. Just click the link already.

In this report, we will utilise all the insights we have gained from ratings data to answer a more casual question: **Who are the greatest players of all time?**.

To the best of our knowledge, this is the most detailed and statistically thorough report ever written on the topic. We hope you will enjoy it.

## Motivation

The ICC publishes a list of Best-ever Ratings for batsmen and bowlers in every format, but they merely list the top ratings achieved by each player at any time during their career regardless of their ratings during the span of their careers, or the ratings of their competition during that time.

For example: The best-ever ODI bowler of all time according to the ICC's list is Joel Garner (WI), who achieved a career-best rating of 940 on 1985-04-17. This is a great achievement, but we need to look at it in context. In his 7-year long ODI career:
* Garner was the top-rated bowler in the World for only 2 years during 1987-1989.
* Dennis Lillee (AUS) had a higher rating than Garner for 3 years during 1980-1983.
* Richard Hadlee (NZ) had a higher rating than Garner for 1 year (1983), and was neck-in-neck with Garner for another 1 year (1984).

Overall, while Garner did achieve a best-ever rating of 940, he was the top-rated bowler for only 2 years or ~30% of his ODI career.

Moreover, 900+ ratings were all too common for ODI bowlers in the 1980s. Due to changes in the rating algorithm for ODI bowlers in 2008-09, today's top ODI bowlers rarely achieve a rating above 800. This makes it impossible to compare today's Bumrah to yesterday's McGrath.

Clearly, the ICC's ranking based on best-ever ratings can use some improvement.

## The Limitations of Ratings
This should go without saying, but ratings do not tell the full story about a player's performance. A player's rating is just a number between 0 and 1000 that indicates their current form based on the moving average of a secretive formula used by the ICC.

Cricket is so, so much more than that.

However, most articles of top players that we have read online including those from reputed websites are either completely subjective, or they have used less sophisticated numbers like averages and strike rates in their analysis.

Assuming player ratings to be the ground-truth for performance, and making some adjustments and aggregations over time, we believe that we have come up with the most rigorously defined all-time rankings for players in each format.

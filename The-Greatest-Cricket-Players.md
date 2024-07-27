> [!WARNING]
> THIS REPORT IS A **WORK IN PROGRESS**

# Introduction

## What are Player Rankings?

The ICC maintains and publishes a list of batting, bowling and all-rounder rankings for each format on their [Rankings Website](https://www.icc-cricket.com/rankings). Players are assigned ratings on a scale of 0 to 1000 based on their recent performances, and then ranked in decreasing order of rating.

These ratings (and therefore rankings) are updated regularly: usually at least once a week per format when international cricket is played in that format. At any given time, the top 100 ranked batsmen, bowlers and all-rounders and their ratings in each format can be viewed on the rankings website.

## Background

In our report on ICC Player Rankings, we took a deep-dive into historical ratings data.
* We looked at how the ratings data is distributed and how it changes over time.
* We then identified several quirks of the algorithm that can affect players' ratings in unexpected ways.
* Finally, we proposed several improvements to the ratings system to make it more reliable and better adapted to the modern game.

> [!TIP]
> If you are mathematically-inclined and interested in learning more about player ratings, we encourage you to read the [[Full Report on our Deep-Dive | A Deep‐Dive into ICC Player Rankings]].
> > We know you're reading, Mike Hussey. Just click the link already.

In this report, we will utilise all the insights we have gained from ratings data to answer a more casual question: **Who are the greatest players of all time?**.

> To the best of our knowledge, this is the most detailed and statistically thorough report ever written on the topic. We hope you will enjoy it.

## Motivation
The ICC publishes a list of Best-ever Ratings for batsmen and bowlers in every format, but they merely list the top ratings achieved by each player at any time during their career regardless of their ratings during the span of their careers, or the ratings of their competition during that time.

For example: The best-ever ODI bowler of all time according to the ICC's list is Joel Garner (WI), who achieved a career-best rating of 940 on 1985-04-17.
  > A rating of 940 is a great achievement, but we need to look at it in context.

In his 7-year long ODI career:
* Garner was the top-rated bowler in the World for only 2 years during 1985-1986.
* Dennis Lillee (AUS) had a higher rating than Garner for 3 years during 1980-1982.
* Richard Hadlee (NZ) had a higher rating than Garner in 1983, and was neck-in-neck with Garner for most of 1984.

Overall, while Garner did achieve a best-ever rating of 940, he was an outstanding top-rated bowler for only 2 out of 7 years (or ~30%) of his ODI career.

> Moreover, 900+ ratings were all too common for ODI bowlers in the 1980s. Due to changes in the rating algorithm for ODI bowlers since then, today's top ODI bowlers rarely achieve a rating above 800.
>
> This makes it impossible to compare today's Bumrah to yesterday's McGrath.

Clearly, the ICC's ranking based on best-ever ratings can use some improvement.

And in this report we're going to do exactly that.

## The Limitations of Ratings

We are defining greatness in terms of players' ratings only.

> This should go without saying, but ratings do not tell the full story about a player's career. A player's rating is just a number between 0 and 1000 that indicates their current form based on the moving average of a secretive formula used by the ICC.

Cricket is so, so much more than that.

> Most articles about top players that we have read online (including those from reputed publications) are either completely subjective or they have used less sophisticated numbers like averages and strike rates in their analysis.
>
> Ratings already account for many shortcomings of these basic statistics, by taking into account several factors about a match such as playing conditions and opposition strength.

With all our insights about the nuances of the ratings system from our deep-dive, we can use the 100+ years of ratings data at our disposal to create what we believe is a much more thorough all-time ranking system.

We will do the following:
* First, we will assume that a player's ratings are the ground-truth for their form and performance.
* Then, we will make adjustments and aggregations over time to the ratings data to account for some of the flaws in the ratings system that we identified in our deep-dive.
* Finally, we will apply a rigorously defined criteria to our adjusted and aggregated ratings data to identify the greatest players of all time in each format.

> So, as long as we all agree that the ratings system is far from perfect, that greatness is subjective, and that this is just a silly list-making exercise, let's dive right into it.

> [!TIP]
> Some wide-format graphs may not render in a legible size on smartphones. It is recommended to read this report on a computer or tablet.

----------------------

# Chapter 1: Greatness

## What makes a player "Great"?
To be considered one of the greatest, a player should meet the following criteria:
1. They must have been the best (or one of the best) players in the World at some point in their career,
1. They must have outperformed most of the competition at some point in their career, and
1. They must have done both of the above for a longer period of time than others.

> We want to emphasise point 3 above: In our opinion, it is not enough for a player to achieve a top rating that is much higher than their contemporaries one or two times or for a short period in their careers.
>
> **It is consistency and longevity that make a player great**.
>
> This is why Sachin Tendulkar (IND) is remembered as a GOAT today but Kevin Pietersen (ENG) isn't.

## GOAT vs the Competition
Speaking of Sachin Tendulkar, here's how his rankings compare to the competition.

Figure 1.1 below shows Tendulkar's ODI batting ratings for the 22-year period span of his career (1991-2012). Ratings for seven other top ODI batsmen are also plotted for comparison.

### Figure 1.1

<details><summary> About this Figure </summary><br>

This graph shows ODI battings ratings for Sachin Tendulkar (in blue) and seven other batsmen between 1991 and 2012.
* On the horizontal axis (bottom scale) is time. Ratings for each player on each date are plotted.
* On the vertical axis (left scale) are ratings.
  > Note that the ratings scale starts at 500 since we are only looking at the top batsmen.
</details>

<details><summary> Show Figure 1.1 </summary><br>

  * <details><summary> ODI Batsmen: Sachin vs Competition </summary><br>
      <img src="images/line/comparison/INDTendulkar_AUSJones_SAAmla_WILara_INDDhoni_AUSBevan_AUSGilchrist_AUSPonting_odi_batting_1991_2013.png" width = 960 height = 540>
    </details>
</details>

> **Figure 1.1**: ODI batting ratings for Sachin Tendulkar (IND) compared to seven top competitors during 1991-2012.
>
> There were other top-ranked players like Mike Hussey (AUS), Sanath Jayasuriya (SL), AB de Villiers (SA) and many more for short periods during this time. We have only shown the 7 players that were at the top for the longest time for comparison.

#### Observations
Note how Tendulkar hardly ever had the top rating among ODI batsmen.
  > Even his best-ever rating of 887 (on 1998-11-13) came at a time when Brian Lara (WI) had an identical rating of 886.

Table 1.1 below shows a summary of top-rated players from figure 1.1 compared to Tendulkar.

| Years | Top Player(s) |
| ---: | :--- |
| 1991-1992 | Dean Jones (AUS) was top-ranked |
| 1993-1998 | Brian Lara (WI) was top-ranked |
| 1999-2001 | Michael Bevan (AUS) was top-ranked |
| 2002-2004 | Tendulkar jostled for top position with others |
| 2005-2007 | Adam Gilchrist (AUS) and Ricky Ponting (AUS) <br> were both top-ranked|
| 2008-2010 | MS Dhoni (IND) was top-ranked |
| 2011-2012 | Hashim Amla (SA) was top-ranked |

> **Table 1.1**: Summary of players who had a higher ODI batting rating than Sachin Tendulkar from 1991 to 2012.

All this doesn't look great for Tendulkar until you consider this fact:

Sachin was among the World's Top 5 ODI batsmen for a total of 3878 calendar days during this time.
  > That's more than 10 total years during his 22-year career!

This is the kind of greatness we are trying to uncover in our analysis that a list of best-ever ratings never can.
  > Let's build towards it step-by-step.

-----------------------------------

# Chapter 2: The Top-Ranked Players
Our first steps towards finding the greatest players is to find players that were ranked amongst the best in the World for the longest time.

## The Best for the Longest
Let's begin by looking at only the top-ranked player on each day.

Figure 2.1 below shows batsmen and bowlers in all three formats who were ranked 1st for the most number of days.

### Figure 2.1

<details><summary> About this Figure </summary><br>

This graph shows the players that stayed at Rank 1 for the longest number of calendar days in their career. There is one graph each for batsmen and bowlers and in all three formats.
* On the horizontal axis (bottom scale) are players, ordered by total number of calendar days at Rank 1.
* On the vertical axis (left scale) are the total number of days each player spent at Rank 1.
  > The higher the bar, the more calendar days that player spent at Rank 1.
  
  > Bars for players are colored the same as their national teams.
</details>

<details><summary> Show Figure 2.1 </summary><br>

  * <details><summary> Test Batsmen  </summary><br>
      <img src="images/bar/timeattop/test_batting_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> Test Bowlers  </summary><br>
      <img src="images/bar/timeattop/test_bowling_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Batsmen  </summary><br>
      <img src="images/bar/timeattop/odi_batting_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Bowlers  </summary><br>
      <img src="images/bar/timeattop/odi_bowling_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Batsmen  </summary><br>
      <img src="images/bar/timeattop/t20_batting_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Bowlers  </summary><br>
      <img src="images/bar/timeattop/t20_bowling_unfiltered_top1_20.png" width = 540 height = 540>
    </details>
</details>

> **Figure 2.1**: Players who were ranked 1st for the longest calendar time. There is one graph each for batting and bowling ratings in each format (Tests, ODIs, T20Is).

#### Observations


#### Limitations

## The Best for the Most Games

### Figure 2.2

<details><summary> About this Figure </summary><br>

This graph is similar to figure 2.1 above, but instead of calendar days, only days when there was a global change in ratings are counted.
</details>

<details><summary> Show Figure 2.2 </summary><br>

  * <details><summary> Test Batsmen  </summary><br>
      <img src="images/bar/timeattop/test_batting_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> Test Bowlers  </summary><br>
      <img src="images/bar/timeattop/test_bowling_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Batsmen  </summary><br>
      <img src="images/bar/timeattop/odi_batting_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Bowlers  </summary><br>
      <img src="images/bar/timeattop/odi_bowling_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Batsmen  </summary><br>
      <img src="images/bar/timeattop/t20_batting_top1_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Bowlers  </summary><br>
      <img src="images/bar/timeattop/t20_bowling_top1_20.png" width = 540 height = 540>
    </details>
</details>

> **Figure 2.2**: Players who were ranked 1st for the longest number of days with global ratings change. There is one graph each for batting and bowling ratings in each format (Tests, ODIs, T20Is).

#### Observations


#### Limitations



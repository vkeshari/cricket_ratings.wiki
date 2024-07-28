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

> [!TIP]
> Collapse the figures after you are done with them. There are many graphs in this report and they will clutter the page if left opened.

-----------------------------------

# Chapter 2: The Top-Ranked Players
Our first steps towards finding the greatest players is to find players that were ranked amongst the best in the World for the longest time.

## The Best for the Longest
Let's begin by looking at only the top-ranked player on each day.

Figure 2.1 below shows batsmen and bowlers in all three formats who were ranked 1st for the most number of days.

### Figure 2.1

<details><summary> About this Figure </summary><br>

These graphs shows the players that stayed at Rank 1 for the longest number of calendar days in their career. There is one graph each for batsmen and bowlers and for all three formats.
* On the horizontal axis (bottom scale) are players, ordered by total number of calendar days at Rank 1.
* On the vertical axis (left scale) are the total number of days each player spent at Rank 1.
  > The higher the bar, the more calendar days that player spent at Rank 1.

  > Bars for players are colored the same as their national teams.
* The top 20 players with the most number of days at Rank 1 are shown on the graph, but only the top 10 are named (due to space constraints).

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

> **Figure 2.1**: Players who were ranked 1st for the most number of calendar days. There is one graph each for batting and bowling ratings in each format (Tests, ODIs, T20Is).

#### Observations
* In Test cricket: Don Bradman (AUS), Len Hutton (ENG) and Bill o'Reilly (AUS) dominate the charts.
  > Bradman and Hobbs were both at Rank 1 in Test batting ratings for more than 16 total calendar years each!
  >
  > Bill o'Reilly was at Rank 1 in Test bowling ratings for about 10 total calendar years.
* In ODIs: Viv Richards (WI), Brian Lara (WI) are ahead of the pack in batting and Curtly Ambrose (WI) and Shaun Pollock (SA) in bowling.
  > All four of these players were at Rank 1 for 5+ years.
* In T20Is: Babar Azam (PAK) and Virat Kohli (IND) outperform the competition in batting, while Rashid Khan (AFG) alone does it in bowling.
  > Kohli and Azam were at Rank 1 for ~2.7 total calendar years each.
  > 
  > Khan alone was at Rank 1 for ~4 total calendar years, almost 2x the time of the next best Samuel Badree (WI). Khan is the biggest outliers among the competition in all six graphs.

#### Limitations
We note that players from the early days of each format seem to dominate these charts.
  > The reason is simple: There is a lot more cricket being played today and that gives more players the opportunity to rise to the top more frequently.

Consider Don Bradman's example. During his 20-year long career (1928-1948):
* Bradman played only 52 test matches.
  > Sachin Tendulkar, for comparison, played 200 test matches in 24 years (1989-2013), while also playing ODIs.
* At the time when Bradman was playing cricket, an average of only 8 test matches were played every year worldwide.
  > By contrast, 50+ test matches and 120+ ODIs were played in the year 2003 alone.
  
  > Similarly, only 10 ~ 25 ODIs were played per year worldwide during 1975-85, but 140+ were played in 2007.
* Bradman was the top-ranked batsman in 1939 when World War 2 broke out. No international cricket was played while he stayed at Rank 1 until 1946. Jack Hobbs was similarly at Rank 1 during World War 1.
  > Is it fair to count those periods of little or no cricket for these players?
  >
  > What about 2018 and 2020 when few ODI games were played and Virat Kohli was ranked 1st among ODI batsmen?

In summary, if we count the total number of calendar days that a player was at Rank 1, players who were active during periods of little or no cricket gain an unfair advantage over others.

## The Best for the Most Games
To address the above limitations, let's define a new criteria for counting the total number of days that a player was at top rank(s):

We will only count those days for a player when there was some change in ratings globally.
  > In other words, there must have been at least one completed international game on a date somewhere in the World (after which ratings were updated) for the date to be counted for a player in that format.

> This includes days when the player's own national team did not play any games, with the following rationale:
>
> If there was any international cricket completed on a date that led to a change in ratings in a format, then some player somewhere in the World had a chance to outperform the current top-ranked player(s) in that format and take their position.

Figure 2.2 below shows the updated results.

### Figure 2.2

<details><summary> About this Figure </summary><br>

These graphs are similar to figure 2.1 above, but instead of calendar days, only days when there was a global change in ratings are counted.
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

> **Figure 2.2**: Players who were ranked 1st for the most number of days with global ratings change. There is one graph each for batting and bowling ratings in each format (Tests, ODIs, T20Is).

#### Observations
We see, right away, just how much smaller the total number of days become in each format.

* Since there is only one rating change after every 5-day test match, we see a massive reduction in the total number of days at Rank 1 for top players.
  > For example, Don Bradman's total number of days are only 93 now: a 68x reduction vs figure 2.1!
  >
  > That Bradman is still only 7th on the list among test batsmen in spite of only playing 52 games in his career is a testament to his exceptional talent. He is the only player from the early 20th century to stay in the top 10 in spite of how little cricket was played back then.

  > Garry Sobers (WI), Viv Richards (WI) and Steve Smith (AUS) have 21x, 15x and 10x reductions in total no. of days respectively, reflecting the gradual increase in the amount of cricket played during Bradman's, Sobers', Richards' and Smith's eras.

* The reduction in the number of days is less for ODI cricket, and it also reflects the amount of games played in each player's era.
  > For example, Viv Richards (WI), active during the 1980s, sees a 9x reduction whereas AB de Villiers (SA), a modern legend of the ODI game, sees only a 3x reduction.

* Two limited-over bowlers far outperform the competition: Shaun Pollock (SA) in ODIs and Rashid Khan (AFG) in T20Is.
  > Pollock was at Rank 1 for ~1.9x days vs Curtly Ambrose (WI), the closest competition.
  >
  > Once again, Khan outperforms the competition by the most among the 6 graphs: He was ar Rank 1 for ~2.7x days vs Sunil Narine (WI).

* Babar Azam (PAK) still leads the pack for T20I batsmen, but Brian Lara (WI) gets slightly ahead of Viv Richards (WI) to take the lead among ODI batsmen.

We see that the top players on our charts are now those who survived at Rank 1 for the longest time, and did so at times of more competition (when more games were played so there was a higher chance to topple them).

#### Limitations
While the changes in the way we count days has made it more fair for players who survived among tougher competition, we see that recent players now tend to be over-represented on our list.
  > Except Bradman, no other player from before 1950 is left in the top 10 in Test cricket.
  >
  > Similarly, Viv Richards, Dean Jones and Joel Garner are the only ODI players from the 1980s left in the top 10 in ODIs.

  > Should we penalise players if not enough cricket was played in their eras? Would Bradman have stayed at the top of his game if he played four times as many test matches like Tendulkar did?

Clearly, neither solution is perfect, but let's continue working with figure 2.2 for now since it solves more problems than it creates.
  > **We will address this problem decisively in Chapter 3.**

## One of the Best for the Most Games
We have only looked at players at Rank 1 so far.
  > As we saw with Tendulkar's ODI ratings in figure 1.1, being Rank 1 isn't everything.
We now want to look at the longevity of all players at the top of the ratings chart.

Figure 2.3 below shows players by the number of days they spent in the top 3 ranks in each format.

### Figure 2.3

<details><summary> About this Figure </summary><br>

These graphs are similar to figure 2.2 above, but instead of counting days when each player was ranked 1st we count days when each player was in the top 3 ranks.
</details>

<details><summary> Show Figure 2.3 </summary><br>

  * <details><summary> Test Batsmen  </summary><br>
      <img src="images/bar/timeattop/test_batting_top3_20.png" width = 540 height = 540>
    </details>
  * <details><summary> Test Bowlers  </summary><br>
      <img src="images/bar/timeattop/test_bowling_top3_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Batsmen  </summary><br>
      <img src="images/bar/timeattop/odi_batting_top3_20.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Bowlers  </summary><br>
      <img src="images/bar/timeattop/odi_bowling_top3_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Batsmen  </summary><br>
      <img src="images/bar/timeattop/t20_batting_top3_20.png" width = 540 height = 540>
    </details>
  * <details><summary> T20I Bowlers  </summary><br>
      <img src="images/bar/timeattop/t20_bowling_top3_20.png" width = 540 height = 540>
    </details>
</details>

> **Figure 2.3**: Players who were ranked 1st, 2nd or 3rd for the most number of days with global ratings change. There is one graph each for batting and bowling ratings in each format (Tests, ODIs, T20Is).

#### Observations
* We note that most graphs now look flatter than before, indicating that many players reach the same level of long-term performance among the top 3 ranks.
  > However, the two exceptional limited-over bowlers from figures 2.1 and 2.3 still outperform the competition: Shaun Pollock (SA) in ODIs and Rashid Khan (AFG) in T20Is. Similarly, Babar Azam (PAK) stays a class apart among T20I batsmen.
  >
  > This is an indication of just how exceptional these players really are.
* Several players are now elevated from their previous positions, indicating that they were hiding in the shadows of the top ranked players (at ranks 2 and 3) for most of their careers.
  > Some notable examples:
  > * Test Batsmen: Sachin Tendulkar (IND), Brian Lara (WI), Steve Waugh (AUS)
  > * Test Bowlers: Glenn McGrath (AUS), Shaun Pollock (SA), James Anderson (ENG)
  > * ODI Batsmen: Virat Kohli (IND), Sachin Tendulkar (IND), Ricky Ponting (AUS)
  > * ODI Bowlers: Glenn McGrath (AUS), Muttiah Muralidaran (SL), Wasim Akram (PAK)
  > * T20I Batsmen: Aaron Finch (AUS), Mohammad Rizwan (PAK), Alex Hales (ENG)
  > * T20I Bowlers: Adil Rashid (ENG), Wanindu de Silva (SL), Saeed Ajmal (PAK)

  > All these players show big jumps in the number of days they were at Rank 1 vs Top 3 ranks. Tendulkar, in particular, was among the top 3 ranks for 8x as many days (809) as he was at Rank 1 (101)!

In summary, looking at players who were at the top 3 ranks is more fair to players with long careers who were one of the best in the world throughout.

#### Limitations
* The obvious question jumps out at us first: Why consider only the top 3 ranked players?
  > For example, if we look at the top 5 ranked players we get even flatter graphs, and players like Javed Miandad (PAK), Shane Warne (AUS) and Chaminda Vaas (SL) join the top 10 list.
* The other question in our minds is: What does it even mean to be among the top 3 ranked players (or top 5 for that matter) if we're not looking at the ratings of those players? Take a look at figure 2.3.1 below as an example.

#### Figure 2.3.1

<details><summary> About this Figure </summary><br>

These graphs show the top 20 ranked ODI batsmen six months apart on 1999-01-01 and 1999-07-01 respectively.

Rating values above 700 are also shown.
</details>

<details><summary> Show Figure 2.3.1 </summary><br>

  * <details><summary> ODI Batsmen: 1999-01-01  </summary><br>
      <img src="images/bar/topplayers/500_1000_20_odi_batting_1999_1.png" width = 540 height = 540>
    </details>
  * <details><summary> ODI Batsmen: 1999-07-01  </summary><br>
      <img src="images/bar/topplayers/500_1000_20_odi_batting_1999_7.png" width = 540 height = 540>
    </details>
</details>

> **Figure 2.3.1**: Top 20 ranked ODI batsmen on 1999-01-01 and 1999-07-01.

We note the following:
* On 1999-01-01, the top 3 ODI batsmen had similar ratings.
  > Tendulkar, Lara and Bevan all had ratings between 876 and 887. The next best player on that date (Hansie Cronje) was 100+ points behind at 771.
  >
  > On this date, it makes sense to consider the top 3 players as "among the best".
* On 1999-07-01, only six months later, Bevan stood alone at the top with a rating of 882.
  > The next 3 best players (Klusener, Tendulkar, Lara) were ~80 points behind with ratings between 794 and 808.
  >
  > On this date, it makes sense to only consider one player as "among the best". If we looked at the top 3 players, we will unfairly count Klusener and Tendulkar along with Bevan while leaving Lara behind (even though Lara had almost the same rating as the other two).

> This is not a cherry-picked example. This happens all the time. As we saw in figure 1.1, ratings can change frequently. On some days, one or two players stand out. On other days, several players can be bunched up at the top with similar ratings.

The solution, of course, is to not have a fixed number of players considered as "among the best" on each day, but look at the actual ratings on that day to determine who to include.

More specifically, when we look at ratings on each day:
* We first want to select the players who meet both criteria 1 and 2 on that day (they were one of the best and outperformed the competition), as defined in Chapter 1.
* Then, we want to find players who satisfy criteria 3 (met criteria 1 and 2 for the most number of days) from among the selected players on each day.

> [!NOTE]
> By the way, we are not trying to hand-craft a technique to bring Tendulkar, or Bradman, to the top of our list. We use their examples only to point out the quirks of ratings and rankings because of their legendary status and universal admiration in the world of cricket.

## Summary of Chapter 2
We have learned the following:
1. **The Day-Counting Problem**: If we count all calendar days, it unfairly benefits players active at times of little or no cricket. If we only count days when ratings change, we unfairly benefit players who just happened to be active at a time when more cricket was played. We need to find a middle-ground that solves this problem.
1. **The Player-Selection Problem**: We cannot count only the top 1, or top 3 or top 5 ranked players on each day. We need to look at the actual ratings of each player and select those players at the top who have similar ratings. Only then can we aggregate over time for each selected player.

---------------------------------

# Chapter 3: Solving the Limitations
We mentioned two problems above in our summary of Chapter 2. Let's solve each of them now. 

## Solving the Day-Counting Problem


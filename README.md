# Field Goal Percentage Calculator

Basketball box scores reward players who score, but points alone do not reveal how many attempts were needed to produce them. A guard who makes nine shots from twenty attempts has used possessions very differently from a centre who makes nine from twelve, even though both finish with the same number of field goals. A [field goal percentage calculator](https://percentagedecreasecalculator.com/field-goal-percentage-calculator/) turns made shots and attempts into one comparable rate, helping coaches judge shot selection, players track practice progress and supporters read a performance without being misled by raw totals. This repository sets out the definition, the arithmetic, realistic examples and the limits of the statistic, and it includes a working calculator in `index.html`.

## What Field Goal Percentage Measures

Field goal percentage, often shortened to FG%, is the share of a player's or team's field goal attempts that go through the hoop during live play. It covers two-point shots and three-point shots together, while free throws are recorded separately and never enter either side of this calculation. The result can be written as 45% or as .450, following the three-decimal convention used in many basketball publications. Because a made three-pointer is worth more than a made two-pointer, FG% does not capture scoring value perfectly; effective field goal percentage was created to adjust for that difference. Even so, ordinary FG% remains valuable because it is simple, widely published and directly tied to whether attempts become baskets. It says nothing about defensive pressure, shot difficulty or the quality of looks a play created, so it works best beside attempt volume and shot location rather than as a lone verdict on a player.

## The Field Goal Percentage Formula

The formula is deliberately straightforward:

**Field goal percentage = field goals made / field goals attempted x 100**

Made shots are the numerator and all attempts, made and missed, form the denominator. If a player makes 9 of 20 attempts, divide 9 by 20 to get 0.45, then multiply by 100 for 45%. A team that converts 38 of 85 shots records 44.7% after rounding to one decimal place. Attempts must be greater than zero, because a player who has not shot has no percentage rather than a percentage of zero. Blocked shots normally count as missed attempts when the shooter releases the ball, while a shot that is fouled and misses is generally not charged as an attempt under standard basketball scoring rules. Knowing those bookkeeping details keeps a hand-kept practice log consistent with an official box score.

## Worked Examples From Realistic Games

Imagine a school player who shoots 6-for-15 in a regional match. Six divided by fifteen is 0.4, so the performance is 40%, a respectable figure for a perimeter player but low for someone taking mostly layups. A professional forward who goes 11-for-18 reaches 61.1%, showing efficient finishing across a substantial number of attempts. Over a month, a reserve might make 27 of 60 shots, which is exactly 45% and far more informative than a single 2-for-3 night that produces 66.7% from a tiny sample. Team figures work the same way: 41 makes from 92 attempts equals 44.6%. When comparing two players, always report attempts alongside the percentage, because 50% on four shots and 50% on four hundred shots carry very different weight for selection decisions and scouting reports.

## How to Use the Calculator in This Repository

Open `index.html` in a browser, enter field goals made in the first box and field goals attempted in the second, then press calculate. The page divides made by attempted, multiplies by 100 and shows the result with the attempt count for context. Test it with 9 made and 20 attempted; the answer should be 45%. Try 0 made from 5 attempted to see a genuine 0%, then try leaving attempts at zero to see the validation message instead of a meaningless division. Made shots can never exceed attempts in a valid record, so if that happens the calculator asks you to check the figures. Use whole numbers only, and take them from the same game, week or season for both boxes so the rate describes one consistent period.

## Common Mistakes When Calculating FG%

The classic error is adding free throws to field goals. Free throws have their own percentage and including them inflates both numbers in a way that cannot be compared with published statistics. A second mistake is dividing by makes instead of attempts, which reverses the logic and can produce absurd figures above 100%. Some beginners count only missed shots as attempts, forgetting that every make was also an attempt. Others compare a centre who shoots near the rim with a guard who takes contested three-pointers and conclude that the higher percentage always identifies the better shooter, ignoring shot difficulty entirely. Finally, rounding after every game and then averaging those rounded percentages gives a slightly wrong season figure; add all makes and all attempts first, then divide once at the end.

## Frequently Asked Questions

### What is a good field goal percentage?

It depends on position and level. Around 45% is solid for many guards, while interior players often aim above 55% because their attempts come closer to the basket.

### Does FG% include three-pointers?

Yes. Two-point and three-point attempts are combined in ordinary field goal percentage, even though they carry different point values.

### Are free throws counted as field goals?

No. Free throws are tracked separately, with their own made and attempted totals.

### What does 9-for-20 mean as a percentage?

Nine divided by twenty is 0.45, so 9-for-20 equals 45%.

### Why can a player with a lower FG% still be more valuable?

Shot difficulty, three-point value, spacing, passing and defence all matter. A lower percentage on hard, high-value attempts can help a team more than a higher percentage built only on easy finishes.

# EXP System
Aurora has a very custom EXP system. Instead of BASE EXP being based off of the level difference between the highest level member in the party and the mob, instead it is JUST based off of the mob's level. Like Final Fantasy games that came before XI, EXP from mobs scale up as they get stronger. The amount of relative EXP needed to level up is the same as era. There is also a small boost to EXP that varies on mob difficulty level and party size: When fighting T-IT or higher with 3 or less party members, VT-IT with 5 or less party members, and IT with 6 party members.<br><br> 
Actual TNL is based off of the number of Even Match monsters it would take to level up. For instance, level one mobs are always worth 10 EXP and it takes 50 EXP to get to level 2, instead of 100 and 500 respectively. This means that theoretically you could get to level 75 by just killing the level 1 starter mobs, but this would take forever.<br><br>
When deciding EXP values, I focused more on making sure Decent Challenge and Easy Prey mobs scaled as closely as possible with retail. It is very close to 75 era values. Tough and above mobs needed a little more EXP to match retail relative EXP values. Therefore on monsters above the level of the highest party member, there is an EXP bonus. This bonus is 10% for each monster level above the highest member in the party. It is very close to era accurate relative values.<br><br>
Limit Points act as normal except calculations always assume you are level 75, even while under level sync. Conquest Points are what their normal era value would be. Below is a chart that shows mob EXP and TNL values per level.<br><br>

There is a [custom GM command](https://github.com/AuroraFFXI/AuroraASB/wiki/Custom-Commands) for everyone to use to view their/another player's TNL. 
* Using the normal in-game method to check TNL **will not work** after level 28 because of overflow. Addon EXP watch plugins still work, but because of the large number using **!tnl** is recommended because it shows a %.<br>

There are also [custom GM commands](https://github.com/AuroraFFXI/AuroraASB/wiki/Custom-Commands) for a player to toggle on/off a display (in the chat log) of the amount of Conquest Points or Imperial Sanction points gained from killing of mobs.

# Instant Relevel System
At any map vendor, you can pay gil to instantly relevel your jobs. 
* You must be level 1 to use this feature
* The minimum requirement is to die at level 10+ on your current job
* The NPC will level you to 10, 20, 30, 40, 50 60, 65, 70 and 75 if you have died at one of those levels or higher
* The amount of gil is based on the level you are going to and what the highest death for that job was
* You **must** trade the **EXACT** amount of gil the NPC is requesting
* You can talk to a map vendor OR use the [custom GM command](https://github.com/AuroraFFXI/AuroraASB/wiki/Custom-Commands)  **!relevel** to see what your current options are for releveling.

# Level Sync
Because the EXP system is so unique for this server, Level Sync took some work. Base EXP is calculated after adding or subtracting the level difference between your actual level and the syncee to the mobs level. There is a level gap limit of 10 levels (up for negotiation). If you are over the level limit gap, Level sync will still work, but you will get the same EXP as the syncee. 

Example:
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Monster: | Level 17  | 185 Base EXP normally
-- | -- | --
Syncee: | Level 12 | 185 Base EXP [10.67% of a level w/ 1734tnl]
Member1: | Level 10 | 128 Base EXP [12.40% of a level w/ 1032tnl] then the normal Gap Penalty is applied
Member2: | Level 15 | 319 Base EXP [8.79% of a level w/ 3638tnl]
Member3: | Level 25 | 185 Base EXP [0.54% of a level w/ 34449tnl] (Above sync gap)

<!--EndFragment-->
</body>
</html>
Remember, the amount TNL increases exponentially every level, so 185 EXP to a level 28 is very low and 128 EXP for a level 10 is not that much worse than 185 for a level 12.

I hope that all made sense.

# EXP Rings
Dedication effects have also gone through some changes so that there are viable options at all levels. 
* Instead of having an EXP cap to determine when the Dedication effect wears off, they have a fixed duration but have a level range.
* Dedication effect no longer wears off when you get EXP outside of the level range. Bonus EXP is only applied inside the level range. This means you can use EXP rings outside of the level range to bypass the level sync gap (but no bonus EXP). 
* Characters may also carry one ring of each type, but are still limited to 1 new ring or recharge per week.
* While under the effect of Dedication, you are exempt from the level sync gap in the same way as people releveling a job. **Use those rings wisely!**

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Ring | Charges | EXP Bonus | Duration | Level Range | How to Get
-- | -- | -- | -- | -- | --
Chariot Band | 7 | 25% | 1 Hour | 1-25 | 500 CP
Empress Band | 7 | 25% | 2 Hours | 20-49 | 1000 CP
Emperor Band | 3 | 25% | 5 Hours | 45-74 | 2000 CP
Anniversary Ring | 10 | 50% | 2.5 Hours | 1-75 | Beta Testing

<!--EndFragment-->
</body>
</html>

# Base EXP and TNL Values
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Level | Mob EXP | TNL EXP
-- | -- | --
1 | 10 | 50
2 | 12 | 90
3 | 14 | 144
4 | 17 | 216
5 | 21 | 311
6 | 25 | 435
7 | 30 | 597
8 | 36 | 788
9 | 43 | 1,032
10 | 52 | 1,342
11 | 62 | 1,734
12 | 74 | 2,229
13 | 89 | 2,853
14 | 107 | 3,638
15 | 128 | 4,622
16 | 154 | 5,844
17 | 185 | 7,395
18 | 222 | 9,318
19 | 266 | 11,714
20 | 319 | 14,696
21 | 383 | 18,402
22 | 460 | 23,003
23 | 552 | 28,155
24 | 662 | 34,449
25 | 795 | 42,133
26 | 954 | 51,514
27 | 1,145 | 62,962
28 | 1,374 | 76,928
29 | 1,648 | 93,961
30 | 1,953 | 113,298
31 | 2,315 | 136,573
32 | 2,743 | 164,582
33 | 3,250 | 198,280
34 | 3,852 | 238,813
35 | 4,564 | 287,558
36 | 5,409 | 346,165
37 | 6,409 | 416,615
38 | 7,595 | 501,284
39 | 9,000 | 603,022
40 | 10,530 | 716,066
41 | 12,321 | 850,118
42 | 14,415 | 1,009,053
43 | 16,866 | 1,197,458
44 | 19,733 | 1,420,758
45 | 23,087 | 1,685,375
46 | 27,012 | 1,998,900
47 | 31,604 | 2,370,318
48 | 36,977 | 2,810,249
49 | 43,263 | 3,331,254
50 | 49,752 | 3,880,694
51 | 57,215 | 4,577,229
52 | 65,798 | 6,053,386
53 | 75,667 | 7,869,402
54 | 87,017 | 10,094,021
55 | 99,200 | 12,697,582
56 | 113,088 | 15,832,298
57 | 128,920 | 19,595,861
58 | 146,969 | 24,102,909
59 | 167,545 | 29,487,852
60 | 189,325 | 35,593,178
61 | 213,938 | 42,787,543
62 | 241,750 | 51,976,168
63 | 273,177 | 62,830,726
64 | 308,690 | 75,629,072
65 | 345,733 | 89,890,554
66 | 387,221 | 106,485,733
67 | 433,687 | 125,769,331
68 | 485,730 | 148,147,599
69 | 544,017 | 174,085,572
70 | 603,859 | 205,312,171
71 | 670,284 | 241,302,187
72 | 744,015 | 282,725,729
73 | 825,857 | 330,342,694
74 | 916,701 | 385,014,410
75 | 1,000,000 | n/a
76 | 1,100,000 | n/a
77 | 1,210,000 | n/a
78 | 1,331,000 | n/a
79 | 1,464,100 | n/a
80 | 1,610,510 | n/a
81 | 1,771,561 | n/a
82 | 1,948,717 | n/a
83 | 2,143,589 | n/a
84 | 2,357,948 | n/a
85 | 2,593,742 | n/a
86 | 2,853,117 | n/a
87 | 3,138,428 | n/a
88 | 3,452,271 | n/a
89 | 3,797,498 | n/a
90 | 4,177,248 | n/a
91 | 4,594,973 | n/a
92 | 5,054,470 | n/a
93 | 5,559,917 | n/a
94 | 6,115,909 | n/a
95 | 6,727,500 | n/a
96 | 7,400,250 | n/a
97 | 8,140,275 | n/a
98 | 8,954,302 | n/a
99 | 9,849,733 | n/a
100 | 10,834,706 | n/a

<!--EndFragment-->
</body>
</html>
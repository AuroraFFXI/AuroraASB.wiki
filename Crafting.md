# Custom Crafting Changes

* Every character is able to get to level 100 in all crafts (Hurray! No need to level crafting on mules!)
* Desynthing and Breaks have the normal reduced Skillup Rate. 
* A single Synth has a max skillup of .2 below level 60 and 0.1 at or above level 60.

When you are eligible for skillups, you will be notified of your current skillup rate for that synth. When you are eligible for a HQ, you will be similarly notified. The first time you successfully make an item, if you are within skillup range, you will be guaranteed a skillup. The range is current retail, or 10 <ins>**ABOVE**</ins> the recipe cap. When above the recipe cap skillups drastically decrease though. The server also keeps track of how many skillups you get making specific things. Every 0.3 skillups you get, that recipe will start assuming you are one level higher than you are when calculating skillups. However, it starts at +2 difficulty, meaning the first 0.6 skillups received will be at an increased rate, the following 0.3 will be normal, and any after the first 0.9 will be at an increasingly reduced rates. 

Here's an example of someone starting a new craft at 0 making a level 4 synth:

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

Skillups Acquired | Difficulty | Skillup Rate | Notes
-- | -- | -- | --
0.0 to 0.2 | 6 | 59.00% | Faster by 2
0.3 to 0.5 | 5 | 55.00% | Faster by 1
0.6 to 0.8 | 4 | 52.50% | Normal
0.9 | 3 | 48.50% | Slower by 1
1.0 to 1.1 | 2 | 43.50% | Slower by 1 but you also leveled up.
1.2 to 1.4 | 1 | 39.00%    
1.5 to 1.7 | 0 | 35.00% | Calculated as if you are the same level as the Synth
1.8 to 1.9 | -1 | 30.00% | Start seeing quick Diminishing Returns from this point on
2.0 | -2 | 25.00%    
2.1 to 2.3 | -3 | 20.00%    
2.4 to 2.6 | -4 | 15.00%    
2.7 to 2.9 | -5 | 12.50%    
3.0 to 3.2 | -6 | 10.00%    
3.3 to 3.5 | -7 | 7.50%    
3.6 to 3.8 | -8 | 5.00%    
3.9+ | -9 | 2.50% | Minimum rate while eligible

<!--EndFragment-->
</body>
</html>

When eligible for HQs, rates will increase as you don't make that tier. HQ1, HQ2 and HQ3 are kept track of separately. To get a HQ3 you must pass the check for a HQ1 and HQ2, but the displayed number is the overall % chance to get a HQ3.
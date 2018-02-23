# BRANCHES

I have some customized branches of Loop app right now that are based on Loop 1.5.3dev.  I've been using these features for awhile and they are working well.  As with everything, read up first about what the differences are from the standard Loop app features. 


## Alpha:
* remote temp targets are read and implemented from NS
* watchface has pre-meal and workout targets (these will override NS temp targets if both exist at same time)
* automatic updating of NS profile when settings are changed on Loop app
* ability to select/set from three basal profiles (names match Medtronic for ease, but will not automatically sync with pump)
* bolus guard is lowered to 55 (separate from suspend threshold)
* modified the exponential insulin curves to include a 10-min delay for fiasp to begin, 20-min delay for rapid-acting 
* NS's Loop pill will now display active BG targets and EventualBG outside the pill so that you don't have to click-to-read (you can revert back if you'd like...see Line 183 of Loop/Managers/NightscoutDataManager.swift for undo instructions)
* Includes a reduction of the Carb Absorption multiplier to 1.2 (vs 1.5) to help with fiasp's quickness
* Neutral temp basals are set and loop will not reuse existing basals (Loop pill will refresh in NS as a result)
* Apple Watch will autofill recommended bolus amount to 100%
* ios 11.0 or later required
* draws from kdisimone/LoopKit "alpha" branch

## Production:
* Everything alpha has plus a reduction of 1/2 the impact of neg iob (1/2 the rebound prediction) when basals are suspended
* draws from kdisimone/LoopKit "production" branch

## Beta
* Everything alpha has EXCEPT the carb absorption multiplier is still 1.5x.
* Draws from kdisimone/LoopKit "beta" branch

******************
Customizations listed above that require the use of a non-standard LoopKit (in other words, that aren't just Loop code changes alone)
* remote temp targets from NS
* adding an initial delay to the exponential insulin model
* changing the carb absorption multiplier
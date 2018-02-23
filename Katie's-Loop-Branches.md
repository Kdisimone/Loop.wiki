I have some customized branches of Loop app right now that are based on Loop 1.5.3dev.  I've been using these features for awhile and they are working well.  As with everything, read up first about what the differences are from the standard Loop app features. If you decide to build, use a new main app bundle id and test things out first to get comfy. These are not official Loop app features or code, so keep that in mind.

## ns-profile-update
* automatic updating of NS profile when settings are changed on Loop app

## ns-loop-pill
* NS's Loop pill will now display active BG targets and EventualBG outside the pill so that you don't have to click-to-read (you can revert back if you'd like...see Line 183 of Loop/Managers/NightscoutDataManager.swift for undo instructions)

## remote-temp-targets
* remote temp targets are read and implemented from NS (any locally set pre-meal or Workout mode buttons on Loop will take precendence over the remote temp targets in NS, in case both exist at the same time)

## insulin-delay
* modified the exponential insulin curves to include a 10-min delay for fiasp to begin, 20-min delay for rapid-acting.  this accounts for the time it takes to administer the bolus, be absorbed by the body and begin working.

## basal-profiles
* adds the ability to save three separate basal profiles in loop settings and choose which is active basal.  The names of the basal profiles are setup to match the pump's naming scheme for basal patterns, but will not automatically update between pump and Loop.  You'd still need to make them match manually.

## alpha:
* all of the above branches features PLUS:

* bolus guard is lowered to 55 (separate from suspend threshold)
* Includes a reduction of the Carb Absorption multiplier to 1.2 (vs 1.5) to help with fiasp's quickness
* Neutral temp basals are set and loop will not reuse existing basals (Loop pill will refresh in NS as a result)
* Apple Watch will autofill recommended bolus amount to 100%
* ios 11.0 or later required

(draws from kdisimone/LoopKit "alpha" branch because some of the changes require an updated LoopKit as well)

## Production:
* Everything alpha has plus a reduction of 1/2 the impact of neg iob (1/2 the rebound prediction) when basals are suspended

(draws from kdisimone/LoopKit "production" branch)

## Beta
* Everything alpha has EXCEPT the carb absorption multiplier is still 1.5x.

(Draws from kdisimone/LoopKit "beta" branch)

******************
Customizations listed above that require the use of a non-standard LoopKit (in other words, that aren't just Loop code changes alone).  Only alpha, beta, and production branches have been already repointed in the cartfile to be an automatic build.
* alpha
* beta
* production
* remote-temp-targets
* initial-delay
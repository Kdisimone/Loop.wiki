I have some customized branches of Loop app right now that are based on Loop 1.5.3dev.  I've been using these features for awhile and they are working well.  As with everything, read up first about what the differences are from the standard Loop app features. 

If you decide to build, **use a new main app bundle id** for two reasons...

1. The new versions support multiple basal profiles.  Loop apps with multiple basal profiles don't sit nicely when built on-top of old single-basal profile Loop apps.  Things won't work properly.  So, build with a new main app bundle ID the first time you build a multiple-basal profile loop app.

2. Test things out first to get comfy. These are not official Loop app features or code, so keep that in mind.  If you end up not liking the new version, your old version will still be there to come back to this way.

NOTE:  As a result of building with a fresh main app bundle ID, you will need to enter in your Loop settings again to the new loop app.  Future updates of these same multiple-basal-profile apps can use the same main bundle ID, in other words...you can update your spike-beta build in the future using the main app bundle ID that you used to build it in the first place.  And if you decide later that you want to try IRC-spike-beta...you can update using the same main app bundle ID.  It's just that first build of one of these branches that should be with a new ID.  

Since iOS 11.3 was released, you will need Xcode 9.3 and OS X 10.13.2 (high sierra, at a minimum) to build...so you may need to update your Xcode and/or OS X.  Just an FYI.  As always, you can use the LoopDocs to help troubleshoot build errors.

There are spike versions of the main feature branches, and they have the word spike in the name of the branch.  There are also a couple branches with IRC in the name.  Those are for testing a potential new Loop feature called [IRC](https://github.com/LoopKit/Loop/issues/695).  If you decide to use IRC branches, please please please read up on the feature first.  Thanks

## ns-profile-update
* automatic updating of NS profile when settings are changed on Loop app

## ns-loop-pill
* NS's Loop pill will now display active BG targets and EventualBG outside the pill so that you don't have to click-to-read (you can revert back if you'd like...see Line 183 of Loop/Managers/NightscoutDataManager.swift for undo instructions)

## remote-temp-targets
* remote temp targets are read and implemented from NS 

Notes:
1. Any locally set overrides for Pre-meal or Workout mode buttons on Loop will take precendence over the remote temp targets in NS, in case both exist at the same time. 

2. To use remote temp targets in Loop/NS, you will need to add "openaps" (no quotes) to your ENABLE line in your heroku settings (you should also already have careportal on that same line if you are using Loop...both of those are needed for remote temp targets to work).  Then, to implement a remote temp target, you will go to your NS careportal (the plus sign up in the righthand corner) and select "temporary target" from the dropdown menu in the "Event Type".  

3. Temporary Targets must be entered in units of mg/dl in NS...that's just how NS works for now.

4. Ignore the override correction range line in Loop that says "Nightscout" in terms of function...it is merely displaying the last implemented remote temp target.  It is **display only**.

5. The Looping iPhone must have access for the remote temp targets to work.  Loop will not be able to "see" remote temp targets being enacted/canceled unless the iPhone has cell coverage or wifi access and the NS site is working.

6. The Looping iPhone will post a notification to the Looper that a remote temp target has been set, and the remote temp target will display on the BG chart in the main Loop display.

## insulin-delay
* modified the exponential insulin curves to include a 10-min delay for fiasp to begin, 20-min delay for rapid-acting.  this accounts for the time it takes to administer the bolus, be absorbed by the body and begin working.

## basal-profiles
* adds the ability to save three separate basal profiles in loop settings and choose which is active basal.  The names of the basal profiles are setup to match the pump's naming scheme for basal patterns, but will not automatically update between pump and Loop.  You'd still need to make them match manually.

## beta

* all of the above branches features PLUS:

* bolus guard is lowered to 55 (separate from suspend threshold)
* Neutral temp basals are set and loop will not reuse existing basals (Loop pill will refresh in NS as a result)
* Apple Watch will autofill recommended bolus amount to 100%
* ios 11.0 or later required

(Draws from kdisimone/LoopKit "beta" branch)

## alpha:

* all of the above beta branch features PLUS:

* Includes a reduction of the Carb Absorption multiplier to 1.2 (vs 1.5) to help with fiasp's quickness

(draws from kdisimone/LoopKit "alpha" branch because some of the changes require an updated LoopKit as well)

## Production:
* Everything alpha has plus a reduction of 1/2 the impact of neg iob (1/2 the rebound prediction) when basals are suspended

(draws from kdisimone/LoopKit "production" branch)


******************
Customizations listed above that require the use of a non-standard LoopKit (in other words, that aren't just Loop code changes alone).  Only alpha, beta, and production branches have been already repointed in the cartfile to be an automatic build.
* alpha
* beta
* production
* remote-temp-targets
* initial-delay
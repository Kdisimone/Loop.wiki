Please note to the side of this text is a little sidebar on the right. See it? There are more pages you can use over there. Please click on one of those pages if they have a topic that you need.

NOW...there is a new feature in development called Temporary Override Presets. What I'm doing here is earlier than I'd normally do SO READ THIS PAGE DARN IT!!! NO IFs, ANDs, OR BUTs. READ IT. ABSORB IT.

Normal: let a new feature sit in development for awhile why it is tested by a smaller set of people who:
(1) know how to provide valuable debugging feedback if they see errors, and 
(2) don't whine about unexpected errors/inefficiencies because they know that development features can/will have them, and 
(3) willing to rebuild their Loop apps on a more frequent basis so that bug fixes can be implemented and tested.

If you are going to grab one of these branches described below, you should consider those statements above. If you are a brand new user and don't feel comfortable rebuilding your Loop app, then stick to the master branch as described in the Loopdocs.org build instruction. That said, myself and a few others have been testing these branches for a bit and I don't know of any stability or incompatibility issues at this point in time.

## Requirements to build
Early note: Since iOS 12 was released, you will need (at a minimum) Xcode 10.1 and macOS 10.13.6 to build...so you may need to update your Xcode and/or macOS. Just an FYI. As always, you can use the LoopDocs to help troubleshoot build errors. Did you read that?  Need it again?

[LOOP DOCS BUILD ERRORS HELP PAGES](https://loopkit.github.io/loopdocs/setup/build/build_errors/). Use these if you have any troubles during build.

## What is new?
I have a set of customized branches of Loop app right now that are based on Loop v1.9.5dev (as of today February 15, 2019). As of today, Loop v1.9.5dev is actually pretty much equal with Loop v1.9.4 so I feel comfortable basing on dev right now as it stands right now because it should be functionally as stable as v1.9.4. You will notice that the standard Retrospective Correction is on by default and now no longer an optional slider, just FYI.

**These are the following branches that are available:  override-mode, holly, holly-spike, holly-x15fix, spike-master

These new branches are much like the Anna series of branches except they include the Temporary Override Presets as show in [this video](https://www.youtube.com/watch?v=GCYPTHVQERs).

Do not play around with my other branches (including master) *unless there is a page in that right-hand sidebar describing them specifically* , as those are frequently just testing things out and may have undesirable "half-way" done things in there.  Follow the directions on the photo below, or I've included direct download links in the descriptions below now.  The screen below can be found by clicking [here](https://github.com/kdisimone/Loop). 

NOTE: IF you get an error after you try building, please make sure to check the error message and compare with the Build Errors help pages. Match your error message with the ones in the pages and you'll find a solution to implement.

![download help](https://github.com/kdisimone/images/blob/master/download.png)

## Branch: Override-mode

This is a clean version of Loop v1.9.5dev with the Temporary Override Presets feature merged in. This has none of the features that my branches have had in the past...it is simply a clean version with override presets.

Download it [here](https://github.com/Kdisimone/Loop/archive/override-mode.zip)

## Branch: Holly

* Temporary Override Presets. [Watch this video to understand them.](https://www.youtube.com/watch?v=GCYPTHVQERs) You will still need to use good sense with these. Please make an effort to validate your settings are reasonable and ease in responsibly to using this new feature.

READY FOR THE TEST THAT YOU READ THIS PAGE? You will have to confirm the emoji and name of the override preset in order for the "save" button on the preset to be active. If you post in Looped group that you are not able to save your preset, I will send you back to this page in shame and say "You didn't read the wiki, did you?". Make sure you tap on all those little fields in the preset in order to get that "save" button active and blue.  

* Integral Retrospective Correction [IRC](https://github.com/LoopKit/Loop/issues/695)  Read up on it before building if you aren't familiar.  Also, you will need to click on your BG chart turn on the slider for Integral Retrospective Correction if you want it on.

* Automatic updating of NS profile when settings are changed in Loop app

* expanded NS Loop pill info : NS's Loop pill will now display active BG targets and EventualBG outside the pill so that you don't have to click-to-read.  A NEW feature in the Loop pill is a "O" showing the override's overall insulin needs adjustment when it is active. So if Loop app has an override active, the O value will be the override multiplier. For example, a 120% overall insulin needs preset active will display "O:120%" in the Loop pill. If no override is active, no "O" will be displayed.

* Initial Insulin Delay: modified the exponential insulin curves to include a 10-min delay for fiasp to begin, 20-min delay for rapid-acting.  This accounts for the time it takes to administer the bolus, be absorbed by the body and begin working.

* Bolus guard is lowered to 55 (separate from suspend threshold)

* Neutral temp basals are set and Loop will not reuse existing basals (Loop pill will refresh in NS as a result)

* Temp Targets are read and implemented from NS...**_please read additional info in section below_.**

* Apple Watch will autofill recommended bolus amount to 100%

* A fix for the meter BG (red dot) getting uploaded to Nightscout again if you are using a Contour Next meter linked to your Medtronic Pump.  Note for mmol users:  The red dot will display properly as a mmol value on the graph in NS, but if you hover over the red dot, the BG value will display in mg/dL currently.  This is just the way it is right now.  Haven't gotten around to fixing it...but at least the red dot is back and a value you can interpret is back.

click [here](https://github.com/Kdisimone/Loop/archive/holly.zip) to download 

## Branch: Holly-Spike

Everything that Holly has, plus the ability to select Spike app as a cgm source. 

click [here](https://github.com/Kdisimone/Loop/archive/holly-spike.zip) to download 

## Branch: Holly-x15fix

Everything that Holly has, plus a fix for the errant "bolus may have failed" message that appears on some x15 model MDT pumps.  

click [here](https://github.com/Kdisimone/Loop/archive/holly-x15fix.zip) to download 

## Branch: Spike-Master

Spike-master is actually just Loop v1.9.4 master release with Spike integration. It doesn't have any of the Temporary Override Presets. I mention it for people who want a plain Loop-with-Spike build.

click [here](https://github.com/Kdisimone/Loop/archive/spike-master.zip) to download


## About Remote Temp Targets from NS

Notes:
1. Any locally set overrides for Pre-meal or Override (formerly "Workout") mode buttons on Loop will take precedence over the remote temp targets in NS, in case both exist at the same time. 

2. To use remote temp targets in Loop/NS, you will need to add "openaps" (no quotes) to your ENABLE line in your heroku settings (you should also already have careportal on that same line if you are using Loop...both of those are needed for remote temp targets to work).  Then, to implement a remote temp target, you will go to your NS careportal (the plus sign up in the righthand corner) and select "temporary target" from the dropdown menu in the "Event Type".

3. You need to create an override preset in your Loop settings called NSRemote. The capitalization is important, so follow it. You will not be using this override locally, meaning you won't be needing to turn it "on" manually in Loop ever. This is just a placeholder for the information you provide in NS to go into. You can enter any initial values in there that you'd like, they are unimportant. Those initial values will be over-written by whatever values come in from NS as a temp target.

4. The temp target fields are used just the same as previously, but with override targets you can now add the overall insulin needs adjustment to the temp target as well. If you put a value of the overall insulin needs adjustment that you'd like to send with the temp target in the Notes field, that will be implemented as well. For example, if you want the override to be BG targets of 120-140 mg/dl, duration of 60 minutes, and 90% of overall insulin needs...just enter 90 in the notes field and specify the others in their areas as normal. An increased overall insulin needs of 120% would be entered in the Notes field as 120. If nothing is specified in the Notes field, then a default of 100% is assumed. 

5. The Looping iPhone must have internet access for the remote temp targets to work.  Loop will not be able to "see" remote temp targets being enacted/canceled unless the iPhone has cell coverage or wifi access and the NS site is working.

6. The Looping iPhone will post a notification to the Looper that a remote temp target has been set, and the remote temp target will display on the BG chart in the main Loop display. Additionally, similar to other override presets, when the NSRemote preset is active, that NSRemote name and emoji will display on the Looper's phone under the HUD/above the BG chart.

7. Your old IFTTT commands, if you have them, for temp targets will still work. You can optionally add a notes field to your recipes if you'd like.
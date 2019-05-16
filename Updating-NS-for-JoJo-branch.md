FIRST...thank you so much to Jason Calabrese and Ken Stack for working on this new implementation!

If you are using the JoJo branch and want to see the new pill layout...you will need to do three things:

1. Add `override` to your ENABLE line in Heroku settings

2. Update your NS fork's `dev` branch in Github

3. Deploy your updated `dev` branch in your Heroku control panel

4. Turn on your override plugin

## Add override to your ENABLE line

Login to your Heroku site.

Click on the Settings tab

Click on the `reveal config vars` box

Scroll down to the `ENABLE` row and click the pencil on the right side

Add the word `override` to the line and save the edit (do not use commas, do not let autocorrect make that two words)


## Update your NS fork `dev` branch

Copy and paste this line into a new tab on your internet browser:

`https://github.com/your-github-name/cgm-remote-monitor/compare/dev...nightscout:dev`

BUT REPLACE THE `your-github-name` with your actual github account name. Like mine is `kdisimone`.

That will bring up some green button boxes that ask if you want to create a pull request...yes, you want to do that. It should say they can be automatically and ask you to create the pull request. Do it. And then "merge" the pull request at the next green box prompt. 

Once you get that all pull-requested and merged...move onto the next step.

## Deploy your new `dev` branch

Now login to heroku again and this time open the `Deploy` tab.

Scroll to the very bottom of that screen where it says "Manual Deploy"

Note: If your site doesn't have a "manual deploy" section at the bottom, then you need to connect your site to Github. Click on the Github logo and connect to your Github account and then your cgm-remote-monitor as the repo-name to search and connect to. After you finish that connection, the Manual Deploy button and dropdown menu of branches will appear at bottom of screen to continue with.

![](https://github.com/Kdisimone/images/blob/master/github.png)

Choose the `dev` branch from the dropdown menu to select a branch to deploy

Click the black "deploy branch" button and wait until it finishes

## Turn on your override plugin

In your NS site, click on the settings (the three horizontal lines in the upper right corner)

Scroll down to the plugins. 

Click on the `override` box to turn it on. 

Press the Save button.

ALL DONE

***

![](https://github.com/Kdisimone/images/blob/master/IMG_3949.PNG)

So what is new with the updated NS and JoJo?

1. For podders, the pump reservoir will display `50+` rather than nothing when pod is over 50 units full. In the event that a Loop misses an upload or pod reading for 15 minutes...the pill may default to showing 50+ units again...this is a known issue and will be addressed in Loop code during subsequent updates.

2. There is a new squiggle line in the Loop pill box that will be pointing to your Eventual BG value from Loop. So, at a glance, you'll know what eventual BG Loop is predicted to be in 6 hours time. This helps if you are wondering why Loop might be taking certain actions...as temp basal recommendations depend on your eventual BG (and predicted BG curve and suspend threshold).

3. When overrides are active (and you've done the steps above), your override pill box will show BG targets, overall insulin needs %, and the time for when the override is due to expire. If the override is set indefinitely, there will be an infinity symbol.

4. When no overrides are active, the override pill described above will not show.

***

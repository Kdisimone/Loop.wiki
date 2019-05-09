If you are using the JoJo branch and want to see the new pill layout...you will need to do three things:

1. Add `override` to your ENABLE line in Heroku settings

2. Update your NS fork's `dev` branch in Github

3. Deploy your updated `dev` branch in your Heroku control panel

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

Choose the `dev` branch from the dropdown menu to select a branch to deploy

Click the black "deploy branch" button and wait until it finishes

ALL DONE

***


***

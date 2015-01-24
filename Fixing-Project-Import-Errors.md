Some people have been having trouble getting their projects to work properly. After a bit of searching through the depths of the internet, a few solutions may have been found. _If you've found another method to get Eclipse to work, feel free to update this page._

***

## Method 1
Pull from this repo. Hopefully, this will make things work...
`git pull origin master`

## Method 2
If pulling didn't work, you'll need to right click on the project and click on `Properties` (or press `alt-enter`). Next, you'll want to click `Java Build Path` from the navigation pane on the left. Go to `Libraries` and look for `networktables` and `wpilib` (if those don't exist, go to Method 3). Select `networktables` and press the `edit` button. Click on `variable` and select the corresponding location for `networktables`. Repeat for `wpilib`. If either fail to have corresponding locations, continue to Method 3.

## Method 3
Go to the `Java Build Path` as described in Method 2. Go to the `Libraries` tab and select `Add External Jar`. You'll need to navigate to a location where you have `networktables.jar` and `wpilib.jar` stored. Select them and you're done!
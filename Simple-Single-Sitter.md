Rez a box and edit it.  In the Object tab of the edit window change the size of the box as follows:
* `X=2 meters`
* `y=2 meters`
* `z=.2 meters`

Add the following scripts from the nPose V4.00 folder in your inventory:  
* nPose Core V4.00
* nPose Dialog V4.00
* nPose Menu V4.00
* nPose NC Reader V4.00
* nPose Slave V4.00

Add the following notecards from the nPose V4.00 Utility Notecards folder in your inventory:   
* [.init](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/.init)
* [SET:DEFAULTCARD](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:DEFAULTCARD)
* [SET:Utilities:Admin:Adjust](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Admin:Adjust)
* [SET:Utilities:Admin:PosDump](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Admin:PosDump)
* [SET:Utilities:Admin:StopAdjust](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Admin:StopAdjust)
* [SET:Utilities:Admin:Unsit](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Admin:Unsit)
* [SET:Utilities:Admin{owner}](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Admin{owner})
* [SET:Utilities:ChangeSeat{seated}](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:ChangeSeat{seated})
* [SET:Utilities:Offsets{seated}](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Offsets{seated})
* [SET:Utilities:Swap1-2{1~2}](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/[SET:Utilities:Swap1-2{1~2})
* [SET:Utilities:Sync](https://github.com/nPoseTeam/nPose-V4/blob/master/nPose%20Utility%20Notecards/SET:Utilities:Sync)

Click the .init link above to see the lines that need to be inside this notecard.  Make sure all lines are added to your .init notecard in contents of the object.

Pick a single animation from your inventory to be used to animate a sitter and add it to the contents of the object.  For the purpose of this document, I will use the animation named "meditation".  If you don't have this animation, any that you have in your inventory will work.

One more item is needed to complete the nPose object and allow an Avatar to sit and use "meditate".  Open the SET:DEFAULTCARD notecard and add a line to tell nPose which animation and where to position our Avatar.

`XANIM|1|meditation|<0.0, 0.0, 0.0>|<0.0, 0.0, 0.0>`

- `XANIM is the key word nPose uses to say 'this line contains information about an animation.`
- `The vertical bar '|' is a separator that nPose recognizes so it can tell when current data ends and new data begins.`
- `The number '1' tells nPose which seat the information in this line will be associated with.`
- `meditation is the name of the animation file in contents that this line will be using to animate a sitter.`
- `This first vector is the position vector used to position the sitter relative to the nPose enabled object.  This line is simply giving nPose something to get us started.  nPose will give us better numbers in a moment.`
- `This second vector is the rotation vector used for setting the rotation information used by the nPose object.`

Save this notecard and reset the scripts so that nPose scripts will read the .init notecard and load the SET:DEFAULTCARD.  See more about notecard names [Here](https://github.com/nPoseTeam/nPose-V4/wiki/NC-Names).

Now this object will be functional and any single Avatar can sit this object.

To discover what nPose is capable of right now, click for menu and see a button named "DEFAULTCARD" derived from the notecard name.  We just added the line inside of this notecard.  We also see the "Utilities" button derived from the notecards we originally added to the object contents.  The point is that nPose creates the menu buttons from the names of notecards in contents which begin with the keyword `SET:`.

### Adjusting The position and rotation of the animation

Stand from the object and follow the instructions below:

It is possible that the position of our Avatar is correct but not likely.  The following notes will tell you how to adjust the position and rotation of the seated Avatar:

* In the nPose V4.00 folder you should find "nPose Adjuster (animesh FemaleMale, LI=35) V0.14".    
* Add the adjuster to the contents of the nPose object.
* Click the nPose object for menu.
* Select "Utilities" from the menu which appears on your viewer screen.
* Select "Admin" from the menu which appears next on your viewer screen.
* Select "Adjust" from the menu which appears next on your viewer screen.

An Adjuster will be rezzed right where you should be if seated.  If your animation file has copy permissions the adjuster will have a female animesh character attached.  Change the gender of the animesh by clicking the adjuster if needed.  Edit and move this adjuster to the position which best suits your needs.  The new position and information will be sent to your local chat which will look like the line we added to the SET:DEFAULTCARD notecard.  Each time the Adjuster is moved, a new line of information will be sent to local.

When the seated Avatar is in a position that suits your needs, copy the last line from local and replace the line in the SET:DEFAULTCARD notecard for permanent adjustments to be used.  This is an example of the output nPose will send you:    
```
  Set card for this data is 'SET:DEFAULTCARD', SeatNumber: 1

  XANIM|1|meditation|<0.704, 0.685, 1.188>|<0, 0, -135>
```

This completes the nPose setup for a single sitter who is animated with "meditation" animation.

To expand this nPose object and add more pose sets, add another animation to the nPose object and create another SET type notecard to drive this new animation and follow the same instructions to add the contents as described above.  Add this notecard to the same nPose object and you will see another button when clicking for menu to select this pose.

Next add a second seat for Couples: [[Adding Couples Sitters]].
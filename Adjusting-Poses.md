To adjust poses be sure the build includes the base scripts, the Adjuster prim, and the notecard(s) to call the Admin menu.  See [Utility Notecards](Utility-Notecards) for more information on getting the Admin menu.

Find the Adjuster prim within the nPose folder contents.  This prim is a full perm vertical rectangle with painted sides and will have 2 animesh figures (female and male) linked to the adjuster bar.  No need to sit to adjust position/rotation now, just click the bar to swap from female to male and visa versa.  Add this Adjuster to the contents of the prim that the nPose slave script resides.  

The Adjuster contains a special script which will report it's position back to nPose when moved.  The corresponding seat position is then updated to this new position and the notecard contents for this line is chatted to local for the owner only.  This seat position will remain until a notecard is processed by nPose.  To make this position permanent, copy the line from local and use that to replace the line in the corresponding pose set notecard.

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
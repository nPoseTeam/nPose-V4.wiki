### Introduction
This exercise is set up to use the Object that was made in [Simple Single Sitter](Simple-Single-Sitter).  nPose has the ability to rez props and position them as needed to make your scene as real as possible.    
nPose has the ability to:
* Rez or derez a prop at the click of a menu button.
* Rez or derez a prop in conjunction with the click of a menu button which changes a pose set.
* Rez or derez a prop at some time after a menu click event.
* Rez or derez a prop only if a sitter sits in a particular seat.
* Rez or derez multiple copies of a prop at different positions.
* Rez a prop and associated it with a specific prop group number for better control of derezzing props.
* Rez a prop set to be used with temp attach.
* This list could probably go on and on to include more imaginative ways of doing things in SL.   
_**To make all this work we need to add a plugin into contents of the object we set up here:  [Simple Single Sitter](Simple-Single-Sitter).  You must also add this same plugin in the contents of the prop to be rezzed.**_
_**Locate `nPose V4.00 PROP ~ boxed` and unpack it.  In this package find this script to be used as above: `nPose Prop Plugin V4.00`**_
_**If you do not have this package you can find it inworld [Here](http://maps.secondlife.com/secondlife/Newt/131/197/60).**_

### Rez a prop by menu
All we need to do to rez this prop are as follows:    
* When the prop plugin has been added to the prop, take this prop back into your inventory.
* Add this prop to the Object from your inventory.
* Make a notecard in your inventory and name it SET:Rez Prop.
* In the contents of this new notecard add the following line:
    * `PROP|propName|<0,0,1>|<0,0,0>`
* Save and close this notecard.
* Add it to your nPose object.    

For PROP line syntax look [HERE](NC-Contents#prop).

You should now be able to click for menu and see the menu button "Rez Prop" and it should rez your prop as expected.

### Adjusting the prop to where you want it to be
Adjusting the prop is easy.  Simply edit that prop and move it into position.
The prop will report a line in local for you to copy and replace in the notecard for permanent usage.

### Make a prop die
* Make another notecard in your inventory and name it SET:Prop Die.    
* Edit the new notecard and add the following line:    
    * `PROP_DO|*|*||DIE`    
    * See usage for PROP_DO [Here](https://github.com/nPoseTeam/nPose-V4/wiki/NC-Contents#prop_do).    
* Save and close the notecard.    
* Add it to the nPose object.    
* Now test the Prop Die menu button.

### Rez a prop when selecting a pose from menu



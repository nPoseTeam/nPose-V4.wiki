### UDPBOOL and Toggle Buttons

Here is a way to control menu buttons such that only the relavent button will appear.  The example I will use is to only display the `SET:Animes:Rez` button if the animesh is NOT rezzed and only display the `SET:Animesh:Derez` button if the animesh IS rezzed which we made in [Animesh as a Prop](https://github.com/nPoseTeam/nPose-V4/wiki/Animesh-as-a-Prop).

For this task we will use a UDPBOOL in a button permission.  We will need to initialize a UDPBOOL in a place we know that the animesh would NOT be rezzed so we will initialize it in the .init notecard.
* Edit the .init notecard in your build
* Add a line to initialize a UDPBOOL with some appropriate name.  Add the following line:
    * `UDPBOOL|AnimeshRezzed=0`
* Save and close

We will have to control the state of AnimeshRezzed and change it's state when required within a notecard.  The state should change in two places we've created:
* `SET:Animesh:Rez`    
* `SET:Animesh:Derez`    
In each of these cards we must change the state of AnimeshRezzed.  First lets look at the Rez notecard:
* Edit the `SET:Animesh:Rez` notecard and add a line as follows:    
    * `UDPBOOL|AnimeshRezzed=1` because if this notecard is run, AnimeshRezzed should be true
* Save and close
* Edit the `SET:Animesh:Derez` notecard
* Add a line as follows:
    * `UDPBOOL|AnimeshRezzed=0` because if this notecard is run, AnimeshRezzed should be false
Now we can use the UDPBOOL as a Button Permission in the notecard names such that only one of the buttons will be displayed, the one which is appropriate.
* Edit the name of `SET:Animesh:Rez` and change it as follows:
    * `SET:Animesh:Rez{!AnimeshRez}`  This button will show only when AnimeshRezzed=0
* Edit the name of `SET:Animesh:Derez` and change it as follows:
    * `SET:Animesh:Derez{AnimeshRezzed}`  This button will show only when AnimeshRezzed=1

Done.  Give it a try.    
This little exercise shows you how to create UDPBOOLs and how to maintain the status so they can be used in a Button Permission.  UDPBOOLs can also be created and used as Line Permissions so that certain lines within notecards can be run or not run depending on situations you create and maintain a status.
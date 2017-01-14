Within the nPose system this plugin can be used in conjunction with a SET card to move the seated Avatar to a 'safe' location and impose some appropriate animation before the plugin is called.  This allows the sitter to stand in a controlled way.

**EXAMPLE FOR A SINGLE SITTER BUILD:**   
* Create a notecard named 'SET:Stand'.   
* Inside the notecard add a lines to move and impose an animation for the menu user.   
```
SCHMO|1|[RNP] nPose Special_Default_Static pose|<1.965729, 2.043173, 0.778565>|<0.000000, 0.000000, 0.000000>|
SCHMO|2|[RNP] nPose Special_Default_Static pose|<-1.417175, 1.963583, 0.799561>|<0.000000, 0.000000, 0.000000>|
SCHMO|3|[RNP] nPose Special_Default_Static pose|<-0.434982, 1.974703, 0.830566>|<0.000000, 0.000000, 0.000000>|
SCHMO|4|[RNP] nPose Special_Default_Static pose|<0.694916, 1.987732, 0.803467>|<0.000000, 0.000000, 0.000000>|
```
* Make any adjustments to the position which will position the sitter where they will stand and save them to the notecard.   
* Add more lines to call the Dismount plugin.  Using a SATMSG will unsit this menu user only after they have changed poses.   
```
SATMSG|-221|1|%AVKEY%|1
SATMSG|-221|2|%AVKEY%|2
SATMSG|-221|3|%AVKEY%|3
SATMSG|-221|4|%AVKEY%|4
```

This is all there is to the Dismount plugin.
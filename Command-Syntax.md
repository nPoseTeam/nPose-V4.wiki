All commands syntax are covered in this documenunt.




|Command      | Syntax     |
| ----------- | -----------|
| [COPY](Command-Syntax#seat_init)     | `COPY|item[|item...]`      |
| [DEF](Command-Syntax#def)    |`DEF|keyword|seat#=setting[|seat#=setting]`                                |
| [DEFAULTCARD](Command-Syntax#defaultcard)    |`DEFAULTCARD|ncName`                                |
| [DIE](Command-Syntax#die)    |`Used with [PROP_DO](Command-Syntax#prop_do)'                                |
| [LINKMSG](Command-Syntax#linkmsg)    |`LINKMSG|arbNum|message[|%AVKEY%]`                                |
| [MACRO](Command-Syntax#macro)    | `MACRO|macroName=macroValue[|macroName=macroValue[|...]]` |
| [MENUPROMPT](Command-Syntax#menuprompt)    | `MENUPROMPT|theText` |
| [ON_ALL_EMPTY](Command-Syntax#on_all_empty)    | `ON_ALL_EMPTY|csv seat#|nPose command` |
| [ON_ALL_FULL](Command-Syntax#on_all_full)    | `ON_ALL_EMPTY|csv seat#|nPose command` |
| [ON_ALL_NOT_EMPTY](Command-Syntax#on_all_not_empty)    | `ON_ALL_NOT_EMPTY|csv seat#|nPose command`                               |
| [ON_ALL_NOT_FULL](Command-Syntax#on_all_not_full)    |    `ON_ALL_NOT_FULL|csv seat#|nPose command`                            |
| [ON_ENTER](Command-Syntax#on_enter)    | `ON_ENTER|csv seat#|nPose command`                                |
| [ON_EXIT](Command-Syntax#on_exit)    |       `ON_EXIT|csv seat#|nPose command`                          |
| [ON_LOST](Command-Syntax#on_lost)    |   `ON_LOST|csv seat#|nPose command`                              |
| [ON_NEW](Command-Syntax#on_new)    |  `ON_NEW|csv seat#|nPose command`                               |
| [ON_SIT](Command-Syntax#on_sit)    |  `ON_SIT|seat#|nPose command`                               |
| [ON_UNSIT](Command-Syntax#on_unsit)     | `ON_UNSIT|csv seat#|nPose command`                                |
| [OPTION](Command-Syntax#option)    |  `OPTION|optionName=optionValue[|optionName=optionValue[|...]]`                               |
| [PARENT_DO](Command-Syntax#parent_do)     |   `PARENT_DO|nPose command`                              |
| [PLUGINCOMMAND](Command-Syntax#pluginmenu)       |   `PLUGINCOMMAND|commandName|linkMessageNumber`                             |
| [PLUGINMENU](Command-Syntax#pluginmenu)       |  `PLUGINMENU|pluginName|[pluginMenuParameters[|pluginActionParameters]]`                              |
| [POS](Command-Syntax#pos)        |   `POS|pos`                             |
| [PROP](Command-Syntax#prop)        |`PROP|propName|<propPosition>|<propRotation>[|groupNumber|[quiet]]`                                |
| [PROP_DO](Command-Syntax#prop_do)        |`PROP_DO|propname|csv propGroup|propNameSpace|nPose command`                                |
| [ROT](Command-Syntax#rot)        |`ROT|rot`                                |
| [SEAT_INIT](Command-Syntax#seat_init)        | `SEAT_INIT|#ofSeatsInBuild`                               |
| [TEMPATTACH](Command-Syntax#tempattach)        |`[TEMP]ATTACH|target[|attachmentPoint[|allowInsecureMessages[|PermissionRequestTimeout[|AttachTimeout]]]]`                                |
| [TIMER](Command-Syntax#timer)        |`TIMER|[(string)timerName]|(csv list)seconds|command`                                |
| [TIMER_REMOVE](Command-Syntax#timer_remove)     |`TIMER_REMOVE[|(csv list)Names]`                                |
| [UDPBOOL](Command-Syntax#udpbool)     |`UDPBOOL|udpName=udpValue[|udpName=udpValue[|...]]`                                |
| [UDPLIST](Command-Syntax#udplist)      |`UDPLIST|udpName=udpValue[|udpName=udpValue[|...]]`                                |
| [XANIM](Command-Syntax#xanim)     |`XANIM|seat#|animationName|<0,0,0>|<0,0,0>[|facial[|seat name]]`                                |
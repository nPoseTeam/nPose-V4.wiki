### Introduction
All commands syntax are covered in this documenunt.




|Command      | Syntax     |
| ----------- | -----------|
| [COPY](NC-Contents#copy)     |  `COPY\|item[\|item...]`      |
| [DEF](NC-Contents#def)    |`DEF\|keyword\|seat#=setting[\|seat#=setting]`                                |
| [DEFAULTCARD](NC-Contents#defaultcard)    |`DEFAULTCARD\|ncName`                                |
| [DIE](NC-Contents#die)    |`Used with [PROP_DO](NC-Contents#prop_do)'                                |
| [LINKMSG](NC-Contents#linkmsg)    |`LINKMSG\|arbNum\|message[\|%AVKEY%]`                                |
| [MACRO](NC-Contents#macro)    | `MACRO\|macroName=macroValue[\|macroName=macroValue[\|...]]` |
| [MENUPROMPT](NC-Contents#menuprompt)    | `MENUPROMPT\|theText` |
| [ON_ALL_EMPTY](NC-Contents#on_all_empty)    | `ON_ALL_EMPTY\|csv seat#\|nPose command` |
| [ON_ALL_FULL](NC-Contents#on_all_full)    | `ON_ALL_EMPTY\|csv seat#\|nPose command` |
| [ON_ALL_NOT_EMPTY](NC-Contents#on_all_not_empty)    | `ON_ALL_NOT_EMPTY\|csv seat#\|nPose command`                               |
| [ON_ALL_NOT_FULL](NC-Contents#on_all_not_full)    |    `ON_ALL_NOT_FULL\|csv seat#\|nPose command`                            |
| [ON_ENTER](NC-Contents#on_enter)    | `ON_ENTER\|csv seat#\|nPose command`                                |
| [ON_EXIT](NC-Contents#on_exit)    |       `ON_EXIT\|csv seat#\|nPose command`                          |
| [ON_LOST](NC-Contents#on_lost)    |   `ON_LOST\|csv seat#\|nPose command`                              |
| [ON_NEW](NC-Contents#on_new)    |  `ON_NEW\|csv seat#\|nPose command`                               |
| [ON_SIT](NC-Contents#on_sit)    |  `ON_SIT\|seat#\|nPose command`                               |
| [ON_UNSIT](NC-Contents#on_unsit)     | `ON_UNSIT\|csv seat#\|nPose command`                                |
| [OPTION](NC-Contents#option)    |  `OPTION\|optionName=optionValue[\|optionName=optionValue[\|...]]`                               |
| [PARENT_DO](NC-Contents#parent_do)     |   `PARENT_DO\|nPose command`                              |
| [PLUGINCOMMAND](NC-Contents#plugincommand)       |   `PLUGINCOMMAND\|commandName\|linkMessageNumber`                             |
| [PLUGINMENU](NC-Contents#pluginmenu)       |  `PLUGINMENU\|pluginName\|[pluginMenuParameters[\|pluginActionParameters]]`                              |
| [POS](NC-Contents#pos)        |   `POS\|pos`                             |
| [PROP](NC-Contents#prop)        |`PROP\|propName\|<propPosition>\|<propRotation>[\|groupNumber\|[quiet]]`                                |
| [PROP_DO](NC-Contents#prop_do)        |`PROP_DO\|propname\|csv propGroup|\propNameSpace\|nPose command`                                |
| [ROT](NC-Contents#rot)        |`ROT\|rot`                                |
| [SEAT_INIT](NC-Contents#seat_init)        | `SEAT_INIT\|#ofSeatsInBuild`                               |
| [TEMPATTACH](NC-Contents#tempattach)        |`[TEMP]ATTACH\|target[\|attachmentPoint[\|allowInsecureMessages[\|PermissionRequestTimeout[\|AttachTimeout]]]]`                                |
| [TIMER](NC-Contents#timer)        |`TIMER\|[(string)timerName]\|(csv list)seconds\|command`                                |
| [TIMER_REMOVE](NC-Contents#timer_remove)     |`TIMER_REMOVE[\|(csv list)Names]`                                |
| [UDPBOOL](NC-Contents#udpbool)     |`UDPBOOL\|udpName=udpValue[\|udpName=udpValue[\|...]]`                                |
| [UDPLIST](NC-Contents#udplist)      |`UDPLIST\|udpName=udpValue[\|udpName=udpValue[\|...]]`                                |
| [XANIM](NC-Contents#xanim)     |`XANIM\|seat#\|animationName\|<0,0,0>\|<0,0,0>[\|facial[\|seat name]]`                                |

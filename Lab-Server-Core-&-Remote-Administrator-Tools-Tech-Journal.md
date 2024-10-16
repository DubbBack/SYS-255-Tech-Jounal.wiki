Creating a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group:
1.) On AD system open command prompt and type "gpmc.msc"
2.) Under colin.local > SYS-255 right click on Groups and create and name a new GPO
3.) Right click on new GPO and click edit
4.) Under User Configuration > Preferences > Windows Settings > Drive Maps
5.) Right click on Drive Maps and select New then Mapped Drive
6.) Under Action select create > Location = \\FS01\Sales > Reconnect = check box > Drive letter = S 
*Don't hit ok yet*
7.) Click on the common tab and check the box for Item-level targeting 
8.) Click targeting > New Item > Security Group > Enter the name Sales-Users and hit > ok > ok
9.) in ad and fs enter gpupdate /force into a command line
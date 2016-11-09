
## ### Getting the Ocullus Remote to work
By default the Oculus remote is set to mirror gamepad buttons. From the comments it sounds like this was so some older apps would just work with the remote without needing to build new input mappings. If you want to use the real Oculus remote input mappings, open your project's DefaultEngine.ini and add the following:

[OculusRemote.Settings] bRemoteKeysMappedToGamepad=False

 If you DONT want to add anything to your .ini you can use "special right" and "special left" nodes - but you wont have access to volume or home buttons..

Enter = SpecialRight` Back = SpecialLeft

## ### Accepting input from player controller
To get the pawn or character to accept input there is one setting that is immmportant. Select Character, then under Details go to Pawn. For Auto posesses Player choose Player 0.

![](file://C:\Users\marti\Desktop\Capture.PNG)

The application will consist of two main activities - Play Bingo mode and Route planner assistant. For each of them, we created the paper prototype with wireframes and tested on users. Here you can find what wireframes were tested, and what screens is planned to implement in main user flow.

## Bingo game module

The user will start from the login screen. After that user will choose an option for further action - go to Gaming mode. Gaming mode selection consists of two types of game: Bingo or Quiz - which screen interfaces look the same except object definitions. In Bingo it is a picture and in Quiz they are written like questions. We will test Bingo game, as it is more simple to simulate in the paper prototype. Also, camera QR code scanner view will be necessary, as a success screen where all items are found. 

1. First of all goes Login screen where user can authorise himself or register with email. 
![](http://www.clipular.com/c/5472387048144896.png?k=JLyDgiaQM170EXMAGkxBdPTCbEM)
2. Then application identifies location of the user, and if it is in predefined museum location range, application shows museum name on the screen. If location is not identified right or was not found - user sees screen with search field where he can manually search through museum list, and chooses one. 
![](http://www.clipular.com/c/4880059249983488.png?k=_2NK_10lB4MrPyX3LO43AVbDhys)
3. After that user goes to the activity selection screen. In this task we are testing Bingo game task, so other screens in flow will go through Bingo game scenario. On the game mode screen user can choose the game, or enter the code of other game, and compete with friends. By clicking on (?) icon, user gets definition screen, where are described what this code means. After user clicks to the Bingo game button he goes to Bingo game start screen with game code and rules. On “Start” button push, user gets Bingo game interface, with objects grid , timer and point amount. 
![](http://www.clipular.com/c/6516981881896960.png?k=zpsLdNkN3MNfNnmrtifuqqS_lzQ)
4. If user clicks on object - camera mode activates and user is able to scan barcode of object. Depending on is this required object or not, user gets notification, and returns to bingo game screen. Found objects is marked on the grid. After user collects all objects or time runs out, user gets final screen with results. There he is able to share results and show screen of mobile phone to museum workers to get prize. 
![](http://www.clipular.com/c/6703609552306176.png?k=HKJWzB8__HeAomP0Q4mh2I8e6ng)

## Route planner assistant
The route planning activity will be tested by giving users tasks to be performed on the same paper prototype as used in Bingo, with a structured sequence of tasks. In this scenario, users will log in, select the museum, inform their visitation preferences and follow a visitation sequence built specifically for them, where they'll be able to learn more about that specific attraction.

This feature aims at helping museum visitors to make the most of their experience in a scenario where their time is limited. 

1. Upon arrival at the museum, the user opens the app identifies him/herself either by logging in or registering. Logging in can also be done using external solutions such as Google or Facebook.

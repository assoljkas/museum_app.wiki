The application will consist of two main activities - Play Bingo mode and Route planner assistant. For each of them, we created the paper prototype with wireframes and tested on users. Here you can find what wireframes were tested, and what screens is planned to implement in main user flow. As a paper prototype test result functionality decided to reduce to two modes as also remove game code feature. Below is provided information on screen wireframes what was tested by users.


## Bingo game module

The user will start from the login screen. After that user will choose an option for further action - go to Gaming mode. Gaming mode selection consists of two types of game: Bingo or Quiz - which screen interfaces look the same except object definitions. In Bingo it is a picture and in Quiz they are written like questions. We will test Bingo game, as it is more simple to simulate in the paper prototype. Also, camera QR code scanner view will be necessary, as a success screen where all items are found. 

1. First of all goes Login screen where user can authorise himself or register with email. 

![](http://www.clipular.com/c/5472387048144896.png?k=JLyDgiaQM170EXMAGkxBdPTCbEM)

2. Then application identifies location of the user, and if it is in predefined museum location range, application shows museum name on the screen. If location is not identified right or was not found - user sees screen with search field where he can manually search through museum list, and chooses one.
 
![](http://www.clipular.com/c/4880059249983488.png?k=_2NK_10lB4MrPyX3LO43AVbDhys)

3. After that user goes to the activity selection screen. In this task we are testing Bingo game task, so other screens in flow will go through Bingo game scenario. On the game mode screen user can choose the game, or enter the code of other game, and compete with friends. By clicking on (?) icon, user gets definition screen, where are described what this code means. After user clicks to the Bingo game button he goes to Bingo game start screen with game code and rules. On “Start” button push, user gets Bingo game interface, with objects grid , timer and point amount. **After test Quiz and Game code features decided to remove**

![](http://www.clipular.com/c/6516981881896960.png?k=zpsLdNkN3MNfNnmrtifuqqS_lzQ)

4. If user clicks on object - camera mode activates and user is able to scan barcode of object. Depending on is this required object or not, user gets notification, and returns to bingo game screen. Found objects is marked on the grid. After user collects all objects or time runs out, user gets final screen with results. There he is able to share results and show screen of mobile phone to museum workers to get prize. 

![](http://www.clipular.com/c/6703609552306176.png?k=HKJWzB8__HeAomP0Q4mh2I8e6ng)

## Route planner assistant
The route planning activity will be tested by giving users tasks to be performed on the same paper prototype as used in Bingo, with a structured sequence of tasks. In this scenario, users will log in, select the museum, inform their visitation preferences and follow a visitation sequence built specifically for them, where they'll be able to learn more about that specific attraction.

This feature aims at helping museum visitors to make the most of their experience in a scenario where their time is limited. Below will go wireframes only for Rout planner mode:

1. User is able to choose whether to have his visit planned for him, or just explore the museum on his own.

![](http://www.clipular.com/c/6396348061712384.png?k=Mhr3mrM2sAEVmaWfDdYbjg7a4TE)

2.Once user chooses to create a personalized route, he/she will be asked to inform the topics covered by the museum that interest him/her the most

![](http://www.clipular.com/c/4953964362858496.png?k=pBIRUGggqWtJKBX7V-PvGQntzJ4)

3.Then, he/she informs how much time there's available for the visit

![](http://www.clipular.com/c/6584661506785280.png?k=vK9-hmnJ5B_su5fsTqxOIGsT95U)

4.With the two previous information available, the app is able to create a personalized visit for the user, which should take a couple of seconds to calculate;

![](http://www.clipular.com/c/4664926015848448.png?k=5ltnoziEI3PHG_HC797p5Q-iD4o)

5.Once the personalization is done, the user starts the visit.

![](http://www.clipular.com/c/4661551715057664.png?k=P7oCl3MBxJYQzntc083KmqqFERw)

6.A map is shown with the main museum attractions selected by the app, with instructions of how to get there. Ideally, the app will use WiFi technology available in indoor environments to pinpoint the user's location.

![](http://www.clipular.com/c/5227875969269760.png?k=jC9CEe6D0IHMbk8tBZea54p4sAE)

7. Upon arriving at the attraction, the app shows a brief description and explanation of the attraction the user is seeing, which he can tap to read more about it

![](http://www.clipular.com/c/5395201385562112.png?k=Q-3T5TlOULgI69akJ_MAIuDcx74)

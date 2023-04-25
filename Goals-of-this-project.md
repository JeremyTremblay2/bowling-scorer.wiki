# Goals of this project
## Description

We are a team of two developers (*Mickael* and *Jérémy*) and we decided to create a mobile application to calculate scores for Bowling games. We named it **Bowling Scorer**.  

Bowling is a simple but widespread activity, and we imagined that such a tool would allow users to follow the progress of a game.  

## Use case diagram (User Intentions)

Before starting the development of the app, we imagined in which case it could be used, and we identified the use case diagram present below:

<p align="center">

  ```plantuml
  @startuml
  left to right direction
  actor "Player" as fc
  rectangle "Bowling Player" {
    usecase "Write game results" as UC1
    usecase "Check game results" as UC2
    usecase "Consult some \nstatistics" as UC3
    usecase "Read bowling \nrules" as UC4
  }
  fc --> UC1
  fc --> UC2
  fc --> UC3
  fc --> UC4
  @enduml
  ```  

</p>
We can distinct three differents main use cases :

* First, the objective of this Bowling Scorer is to **allow bowlers to enter their scores for each game played**
* Second, users will be able to consult the different parts carried out, with whom they took place, and of course see the scores of each participant.  
* We also want to incorporate other features, such as the ability to **create player profiles that would be reusable for multiple games**. It would then be possible for users to consult **detailed statistics** and see their progress as the games progress. With this data, they will be able to improve and see their scores increase.  
* Finally, it seems important to remind the **rules of the bowling** in the app because we want to offer a complete tool.

This application really seems to be able to bring relevant features for ever bowling players, whether they are amateurs or confirmed.  

## Use case diagram (App intentions):

<p align="center">

  ```plantuml
    @startuml

    left to right direction
      actor "User" as fc
      rectangle "Bowling Scorer" {
        usecase "Create game" as UC1
        usecase "List past games" as UC2
        usecase "See past game" as UC3
        usecase "Delete past game" as UC4
        usecase "Create player profile" as UC5
        usecase "See the active game" as UC6
        usecase "Check players scoreboards" as UC7
        usecase "Edit player scoreboard" as UC8
        usecase "Check player statistics" as UC9
        usecase "Check bowling rules" as UC10
        usecase "List players" as UC11
      }
      fc -- UC1
      fc -- UC2
      fc -- UC5
      fc -- UC6
      fc -- UC10
      fc -- UC11
      fc -- UC8
      fc -- UC9
      UC3 .> UC2 : extends
      UC4 .> UC3 : extends
      UC7 .> UC6 : extends
      UC8 .> UC7 : include
    @enduml
  ```
</p>

| Name | Objectives | Principal Actors | Secondary actors | Initial conditions | Use senario | End conditions |
| --- | --- | --- | --- | --- | --- | --- |
| Create game | Create a new game for playing bowling | The user | - | Must not have an active game started | The user turn on the app, he want to create a game with his friends, he create his game | 1) The user close the app, his game is saved, he can get back his data when he restart the app </br> 2) The user delete the active game |
| List past games | List all past games that exists in the database (10 per 10) | The user | - | - | The user want to list past games, the app must give a way to list past games | The user go on another page of the app|
| See past game | See the details of a past game (participants, scoreboards, ...) | The user | - | The user must to list past games and select one to show details of a past game | The user want to see a past game details, he select a past game in the list. | 1) The user go back </br> 2) The user click delete the past game that he check |
| Delete past game | Delete the selected past game | The user | - | The user must to be in a past game's details | The user want to delete the past game that he seeing. He delelete it, he must confirm the deletion. | 1) The user confirm the deletion, the past game is deleted and the user is send to the past game list </br> 2) The user cancel his action, the user is send to the past game's overview |
| Create player profile | Create a player profile to choose profile image, pseudo, store data like statistics and be able to be add in a game | The user | - | The user must to list players | 1) The user want to create a new profile, he  create a new profile </br> 2) The user want to play a game but has no profile. The app must to provide a way to create a player profile when the user create a game | 1) The user has created his profile, he go back to the player list </br> 2) The user has created his profile while creating a game, he is sent back to game creation |
| See the active game | See the advencement of the active game | The user | - | - | The user want to continue his game, he go in the active game and continue to play | 1) The player go to another part of the app </br> 2) The player delete the game, after a confirmation, the game is deleted and he is sent back to another part of the app |
| Check players scoreboards | See players results in a game (Points, strikes, spares, ...) | The user | - | The user is in the active game overview | The user see in details the scores of the participants in the game overview | The user go back another page of the app|
| Edit player scoreboard | Edit player scoreboards to write some new result or correct a mistake in the board | The user | - | The user see the active game overview | 1) It is the player one's turn, the user write results in the frame that is selected by the app. Next, the frame is written in the player one's table and the turn change to the player two. </br> 2) The user has made a mistake while writing a throw result. He must be able correct it. He click on confirm, the scoreboard redo the nessesary calculation and the game continue normally. | 1) The player validate changes and changes are applied to the scoreboard </br> 2) The player don't validate the changes, the change are not applied to the scoreboard and the user is sent back to the active game overview|
| Check player statistics | See the stats of a player | The user | - | The user list the player profiles | The user want to see the statistics of the player one. The app give a way to the user to be able to see a player's profile in details. | The user go back to another page of the app |
| Check bowling rules | See the bowling rules to understand it | The user | - | The user is in the main menu | The user want some informations about bowling rules. The app must provide a way to read the bowling rules. | The user go back to another page of the app |
| List players | See all existing players | The User | - | The user is in the player list menu | To see existing players, the app must display player profiles | The user go back to another page of the app |
<style>
    .otherPackage {
        background-color: red;
    }
</style>
# Model
Before starting the development of the app, we have made a class diagram correspondig to the [sketches](https://codefirst.iut.uca.fr/git/jeremy.tremblay/bowling-scorer/wiki/Sketches) that we had drawn.  

You can here see the main class diagram we have made for our Bowling Scorer app. We also group some classes together to create small parts of this diagram (packages), and we described them.

If you have a question or a suggestion about these diagrams, you can always open a ticket on the [issue page](https://codefirst.iut.uca.fr/git/jeremy.tremblay/bowling-scorer/issues).

## Full class diagram

> ⚠️ Note: the class diagrams presented below do **not** follow all UML conventions. We declare to use the `-/Attribute` notation to declare a property containing a public accessor and a private setter. Similarly, the notations `+/Attribute`, `~/Attribute` and `#/Attribute` denote public accessors and, respectively, public, internal, protected mutators.

This class diagram is very large, and it is impossible to fit it entirely on a single figure (limit of 5000 characters for a *mermaid* figure). For readability reasons, methods have been removed so it is **INCOMPLETE**. This diagram focuses on describing the links between the classes of the model, but not how it works, which is detailed in the sections below. If you want, you can unflod the section below to see the full diagram (with missing methods):

<details><summary>Show the full class diagram</summary><p>

```mermaid
	classDiagram
    	class ARules {
            <<abstract>>
    		...
        }
        class ClassicRules {
    		...
        }
        class IPossibleThrowResultsRetriever{
            <<interface>>
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int)* IEnumerable~ThrowResult~
        }
        class ClassicPossibleThrowResultsRetriever{
            ...
        }
        class IFullScoreTableDetector{
            <<interface>>
            +IsScoreTableComplete(scoreTable: ScoreTable)* bool
            +IsFrameComplete(frame: AFrame)* bool
        }
        class ClassicFullScoreTableDetector{
            ...
        }
        class IScoreCalculator{
            <<interface>>
            +CalculateScore(frames: IList~AFrame~)* int
            +UpdateLastFrame(frames: IList~AFrame~)*
            +UpdateFromFrame(index: int, frames: List~AFrame~)*
        }
        class ClassicScoreCalculator{
            ...
        }
        class AFrameWriter{
        	<<abstract>>
            #WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)
            +WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)*
        }
        class ClassicFrameWriter{
        	...
        }
        class ClassicLastFrameWriter{
        	...
        }
        class ScoreTable {
        	-/TotalScore: int
        }
        class AFrame {
        	...
        }
    
    	class MissingFrameException{
            ...
        }
    	class Statistics {
            -scores: IList~int~
            -throwResults: IDictionary~ThrowResult, int~

        	-/NumberOfVictory: int
            -/NumberOfDefeat: int
            -/NumberOfGames: int
            -/BestScore: int
            -/Scores: ReadOnlyCollection~int~
            -/ThrowResults: ReadOnlyDictionary~ThrowResult, int~
            
            +/MediumThrow: int
            +/MediumScore: int
        }
        class Player {
            -/Name: string
            -/Image: string
            -/ID: int
        }
        class PlayerManager {
    		...
        }
    	class Game {
            -scores: IDictionnary~Player, TableScore~
            +GameStatusChanged: event EventHandler~GameStatusChangedEventArgs~
        	-/ID: int
            -/IsFinished: bool
            -/CreationDate: DateTime
            -/CurrentTurn: int
            -/CurrentPlayer: Player
            -/Scores: ReadOnlyDictionnary~Player, TableScore~
        }
        class GameManager {
            ...
        }
    
    	class BowlingManager {
        	-/Rules: ARules
            -/CurrentGame: Game
            -/Games: ReadOnlyCollection~Game~
            -/Players: ReadOnlyCollection~Player~
        }
        
        BowlingManager "" --> "1" PlayerManager : -playerManager
        BowlingManager "" --> "1" GameManager : -gameManager
        
        Game "" ..> "" ScoreTable
        Game "" --> "*" Player : -/Players
        GameManager "" --> "*" Game : -/Games
        GameManager "" --> "0..1" Game : -/CurrentGame
    
    	Player "" --> "1" Statistics : -/Statistics
        PlayerManager "" --> "*" Player : -/Players
        PlayerManager "" --> "*" Player : -/SelectedPlayers
        Statistics "" --> "*" Game : -/Games
        
        ScoreTable "" --> "1" ARules : -rules
        ScoreTable "" --> "*" AFrame : -/Frames
        
        ClassicScoreCalculator --|> IScoreCalculator
        ClassicFullScoreTableDetector --|> IFullScoreTableDetector
        ClassicPossibleThrowResultsRetriever --|> IPossibleThrowResultsRetriever
        ClassicFrameWriter --|> AFrameWriter
        ClassicLastFrameWriter --|> AFrameWriter
        ClassicRules --|> ARules
        
        ARules "" --> "1" IScoreCalculator : #scoreCalculator
        ARules "" --> "1" IPossibleThrowResultsRetriever : #throwResultsRetriever
        ARules "" --> "1" IFullScoreTableDetector : #scoreTableDetector
        ARules "" --> "*" AFrameWriter : #writers
    
    	ClassicScoreCalculator "" ..> "" MissingFrameException
    
```

</p></details>

## Package Exceptions

First of all, we defined a custom exception named MissingFrameException which is thrown when a frame is expected but not found.

```mermaid
	classDiagram
        class MissingFrameException{
            +MissingFrameException()
            +MissingFrameException(message: string)
            +MissingFrameException(message: string, innerException: Exception)
            +MissingFrameException(info: SerializationInfo, context: StreamingContext)
        }
```

## Package Score

One of the fundamental aspects of bowling concerns the score, because what makes this activity interesting is being able to compare scores with friends or family. The objective of this package is to bring together a set of classes that will logically manage the calculation of the score and the rules of Bowling.  

```mermaid
	classDiagram
        class ARules {
            <<abstract>>
            +GenerateScoreTable()* IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)*
            +CalculateScore(scoreBoard: IList~AFrame~) int
            +UpdateLastFrame(scoreBoard: IList~AFrame~)
            +UpdateFromFrame(index: int, scoreBoard: IList~AFrame~)
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            +IsScoreTableComplete(scoreTable: ScoreTable) bool
            +IsFrameComplete(frame: AFrame) bool
        }
        class ClassicRules {
			+GenerateScoreTable() IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)
        }
        class IPossibleThrowResultsRetriever{
            <<interface>>
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int)* IEnumerable~ThrowResult~
        }
        class ClassicPossibleThrowResultsRetriever{
            ...
        }
        class IFullScoreTableDetector{
            <<interface>>
            +IsScoreTableComplete(scoreTable: ScoreTable)* bool
            +IsFrameComplete(frame: AFrame)* bool
        }
        class ClassicFullScoreTableDetector{
            ...
        }
        class IScoreCalculator{
            <<interface>>
            +CalculateScore(frames: IList~AFrame~)* int
            +UpdateLastFrame(frames: IList~AFrame~)*
            +UpdateFromFrame(index: int, frames: List~AFrame~)*
        }
        class ClassicScoreCalculator{
            ...
        }
        class AFrameWriter{
        	<<abstract>>
            #WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)
            +WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)*
        }
        class ClassicFrameWriter{
        	...
        }
        class ClassicLastFrameWriter{
        	...
        }
        class ScoreTable {
        	-/TotalScore: int
			+ScoreTable(rules: ARules) IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)
            +UpdateLastFrame()
            +UpdateFromFrame(index: int)
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            +GetPossibleThrowResults(indexFrameToAdd: int, indexToAdd: int) IEnumerable~ThrowResult~
            +IsScoreTableComplete() bool
            +IsFrameComplete(frame: AFrame) bool
            +AreRulesEquals(rules: ARules) bool
        }
        class AFrame {
        	...
        }
        
        ScoreTable "" --> "1" ARules : -rules
        ScoreTable "" --> "*" AFrame : -/Frames
        
        ClassicScoreCalculator --|> IScoreCalculator
        ClassicFullScoreTableDetector --|> IFullScoreTableDetector
        ClassicPossibleThrowResultsRetriever --|> IPossibleThrowResultsRetriever
        ClassicFrameWriter --|> AFrameWriter
        ClassicLastFrameWriter --|> AFrameWriter
        ClassicRules --|> ARules
        
        ARules "" --> "1" IScoreCalculator : #scoreCalculator
        ARules "" --> "1" IPossibleThrowResultsRetriever : #throwResultsRetriever
        ARules "" --> "1" IFullScoreTableDetector : #scoreTableDetector
        ARules "" --> "*" AFrameWriter : #writers
```

We wanted to be able to implement a scoreboard as found in Bowling games. Usually, it has 10 *squares* (because there are 10 moves per player in Bowling). You can see an example of one of these *squares* below:  

<p align="center"> 
    <img src="images/schemes/frame_sample.png">
</p>
> In this example, we have the frame number 5 of a table score. The player mades two shoots, with 2 keels and 7 keels. Its cumulative score is 45.

Each of its *squares* contains at the top the number of the shot (from 1 to 10), then a certain number of boxes corresponding to the number of shots of the player for this shot (2 shots per *square*, except for the last *square* or the player can have up to three shots). Finally, we find at the bottom the cumulative total of points up to the current move. We find a last box as a total sometimes (not mandatory).
A complete scoreboard looks like this for example:  

<p align="center"> 
    <img src="images/schemes/score_table_sample.png">
</p>

> A score table describing the results of a player.

The modeling of these frames and the way it is possible to write in them can be found on the other part of our model available [on this page] (https://codefirst.iut.uca.fr/git/jeremy.tremblay/bowling-scorer/wiki/FrameWriterModel).

-----------  

Then we represent our `ScoreTable` as a collection of those `Frame`s. Of course, this array will contain the total score as a derived attribute, because we don't want to recalculate it every time. It can be schematized this way:  

<p align="center"> 
    <img src="images/schemes/score_table.png">
</p>

#### Package Score.Rules.Calculator

The difficulty here is that the table score will be calculated and manipulated differently depending on the bowling rules that will be used. To have a flexible application allowing to easily change the desired bowling rules, we wanted to set up a system allowing a future user to implement and use his own rules. So we thought of a very expandable design.

For this, we had to identify what these rules were. The first thing that came to mind was how to write in frames, and frames themselves. Indeed, we are not going to manipulate the same frames and write the same things according to the rules that we want. We have to implement a design to leave the possibility to the user, but it has already been described [on this page](https://codefirst.iut.uca.fr/git/jeremy.tremblay/bowling-scorer/wiki/FrameWriterModel), since it is part of a completely separate project.

The difficulty here is to calculate the score through all these frames, since a *strike* or a *spear* earns 10 points immediately and also adds the score of the next two shots to the current stroke. To implement this algorithm, we want to keep a way to easily change this algorithm, but also the way we will add a score to a frame (in particular when this frame has more than two boxes, as in the last frame which leaves the possibility the player to make up to 3 shots). 

We have implemented one interfaces: `IScoreCalculator` which is responsible for providing methods to calculate the score. Our `ScoreTable` then has only one private reference on this interface. This makes it possible to implement the **Strategy** pattern, which, by dependency injection, makes it possible to change the algorithms of calculation and addition of score at runtime, and thus have modular rules, which will be easily modified without breaking existing code.

The `IScoreCalculator` provides methods to update the last frame or a specific frame from an index, as well as a method to recalculate the entire array. `ClassicScoreCalculator` implements this interface and concretely defines how to perform each of these actions by basing itself on the classic bowling rules. It will then perform various traversals of the table to update the frames according to the results that will be added. For example, if an old frame is edited during the game, the ClassicScoreCalculator will be called to compute again the scores from the edited frame to the current Lap. He will follow the steps like this drawing: 

<p align="center"> 
    <img src="images/schemes/frame_calculation_sample.png" alt="IScoreCalculator edition recalculation schema">
</p>

It sometimes throws `MissingFrameException` if it does not find a frame that should normally be present.

This solved our problem for calculating scores, and we deduced the following simple class diagram for this package: 

```mermaid
	classDiagram
        class ThrowResult{
            <<enumeration>>
            ...
        }
        class IScoreCalculator{
            <<interface>>
            +CalculateScore(frames: IList~AFrame~)* int
            +UpdateLastFrame(frames: IList~AFrame~)*
            +UpdateFromFrame(index: int, frames: List~AFrame~)*
        }
        class ClassicScoreCalculator{
            +CalculateScore(frames: IList~AFrame~) int
            +UpdateLastFrame(frames: IList~AFrame~)
            +UpdateFromFrame(index: int, frames: List~AFrame~)
            -ComputeClassicFrame(classic0: ClassicFrame, scoreBoard: IList~AFrame~)
            -Frame1IsNormalOrLast(classic0: ClassicFrame, scoreBoard: IList~AFrame~, calculatedScore: int, selectedFrameIdx: int, nextFrame: AFrame) int
            -FirstIsClassicFrame(nextFrame: AFrame, classic0: ClassicFrame, classic1: ClassicFrame, scoreBoard: IList~AFrame~,  calculatedScore: int, selectedFrameIdx: int) int
            -EncounterLastFrameDirectlySpare(classicLast1: ClassicLastFrame, calculatedScore: int) int
            -EncounterLastFrameSecondly(classicLast2: ClassicLastFrame, calculatedScore: int) int
            -Classic1IsStrike(scoreBoard: IList~AFrame~, selectedFrameIdx: int, calculatedScore: int) int
            -ComputeWithClassic2(classic2: ClassicFrame, calculatedScore: int) int
            -EncounterLastFrameDirectlyStrike(classicLast1: ClassicLastFrame, calculatedScore: int) int
            -ComputeClassicLastFrame(frame0: ClassicLastFrame) int
            -ClassicLastFirstThrowIsSpare(frame0: ClassicLastFrame, computedScore: int) int
            -ClassicLastFirstThrowIsStrike(frame0: ClassicLastFrame, computedScore: int) int
        }
        class AFrame {
        	...
        }
        
        ClassicScoreCalculator --|> IScoreCalculator
        ClassicScoreCalculator ..> ThrowResult
        ClassicScoreCalculator ..> AFrame
        IScoreCalculator ..> AFrame
```

#### Package Score.Rules.Detector

A new problem then appeared and concerned the filling of the score table. Indeed, we need a tool to know if a scoreboard and a particular frame is complete. This is important information since it is necessary to ensure that the user correctly fills in the frame in the application if we want the scores to be calculated correctly. Here is our modelisation: 

```mermaid
	classDiagram
        class ThrowResult{
            <<enumeration>>
            ...
        }
        class IFullScoreTableDetector{
            <<interface>>
            +IsScoreTableComplete(scoreTable: ScoreTable)* bool
            +IsFrameComplete(frame: AFrame)* bool
        }
        class ClassicFullScoreTableDetector{
            +IsScoreTableComplete(scoreTable: ScoreTable) bool
            +IsFrameComplete(frame: AFrame) bool
            +UpdateFromFrame(index: int, frames: List~AFrame~)
            -IsClassicFrameComplete(frame: ClassicFrame) bool
            -IsClassicLastFrameComplete(frame: ClassicLastFrame) bool
        }
        class AFrame {
        	...
        }
        
        ClassicFullScoreTableDetector --|> IFullScoreTableDetector
        ClassicFullScoreTableDetector ..> ThrowResult
        IFullScoreTableDetector ..> AFrame
        ClassicFullScoreTableDetector ..> AFrame
```


In the same way as before, we used the *Strategy* design pattern by defining an `IFullScoreTableDetector` interface which has two methods. The first `IsScoreTableComplete` checks whether a score table given as a parameter is complete or not, and the second `IsFrameComplete` checks whether a frame passed as a parameter is complete or not.
We have implemented a concrete class redefining these two methods and allowing to know if a table of scores and if a frame are complete or not. The `ClassicFullScoreTableDetector` is based on the classic rules of bowling to determine if a frame is incomplete (if only one number is present among the two boxes for example). But with this design, it is still possible to implement other verification systems for other bowling rules.

#### Package Score.Rules.Retriever

Finally, we wondered how the user could do to know what data he should put in the boxes of the frames of the scoreboard. For this, we need to know the `ThrowResult`s that it was possible to fill in from a frame and from an index of the frame (the box that will be filled in the frame).  
In the same way, this kind of calculation is necessarily based on the rules of bowling because more flexible rules will authorize actions which are prohibited in other rules. We applied a design similar to the one above.

```mermaid
	classDiagram
        class ThrowResult{
            <<enumeration>>
            ...
        }
        class IPossibleThrowResultsRetriever{
            <<interface>>
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int)* IEnumerable~ThrowResult~
        }
        class ClassicPossibleThrowResultsRetriever{
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            -ComputeClassicFrame(frame: ClassicFrame, indexToAdd: int) IEnumerable~ThrowResult~
            -ComputeClassicLastFrame(frame: ClassicLastFrame, indexToAdd: int) IEnumerable~ThrowResult~
        }
        class AFrame {
        	...
        }
        
        ClassicPossibleThrowResultsRetriever --|> IPossibleThrowResultsRetriever
        ClassicPossibleThrowResultsRetriever ..> ThrowResult
        IPossibleThrowResultsRetriever ..> AFrame
        ClassicPossibleThrowResultsRetriever ..> AFrame
```

In the same way we find an interface, here `IPossibleThrowResultsRetriever` which declares a method in charge of retrieving the `ThrowResult`s that it is possible to enter in a specific frame, at a specific idex of the frame. The concrete class `ClassicPossibleThrowResultsRetriever` implements this interface and is based on the classic rules of bowling to return the `ThrowResult`s authorized according to a frame and a positioning. To know which `ThrowResult`s are authorized, we list all the possible combinations between each box of each frame. For example, in the rules of classic bowling, when you have a `STRIKE` on the right you can't have anything on the left. Similarly, when we have `7` on the left, we can only have `1`, `2` and `SPARE` on the right. This is an algorithm that is not necessarily complex but above all very exhaustive.
Be that as it may, this modeling fulfills its role by leaving the possibility to future users to implement their own system which will allow users to indicate which results they can place in each box of the table.

### Package Score.Rules

Now that all our rules were defined, our goal was for our ScoreTable to have an abstract version of each of these rules (the interface), which allows dependency injection to specify a behavior. However, we preferred to use composition to group these rules together, since they are rules.

```mermaid
	classDiagram
        class ARules {
            <<abstract>>
            +GenerateScoreTable()* IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)*
            +CalculateScore(scoreBoard: IList~AFrame~) int
            +UpdateLastFrame(scoreBoard: IList~AFrame~)
            +UpdateFromFrame(index: int, scoreBoard: IList~AFrame~)
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            +IsScoreTableComplete(scoreTable: ScoreTable) bool
            +IsFrameComplete(frame: AFrame) bool
        }
        class ClassicRules {
			+GenerateScoreTable() IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)
        }
        class IPossibleThrowResultsRetriever{
            <<interface>>
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int)* IEnumerable~ThrowResult~
        }
        class ClassicPossibleThrowResultsRetriever{
            ...
        }
        class IFullScoreTableDetector{
            <<interface>>
            +IsScoreTableComplete(scoreTable: ScoreTable)* bool
            +IsFrameComplete(frame: AFrame)* bool
        }
        class ClassicFullScoreTableDetector{
            ...
        }
        class IScoreCalculator{
            <<interface>>
            +CalculateScore(frames: IList~AFrame~)* int
            +UpdateLastFrame(frames: IList~AFrame~)*
            +UpdateFromFrame(index: int, frames: List~AFrame~)*
        }
        class ClassicScoreCalculator{
            ...
        }
        class AFrameWriter{
        	<<abstract>>
            #WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)
            +WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)*
        }
        class ClassicFrameWriter{
        	...
        }
        class ClassicLastFrameWriter{
        	...
        }
        
        ClassicScoreCalculator --|> IScoreCalculator
        ClassicFullScoreTableDetector --|> IFullScoreTableDetector
        ClassicPossibleThrowResultsRetriever --|> IPossibleThrowResultsRetriever
        ClassicFrameWriter --|> AFrameWriter
        ClassicLastFrameWriter --|> AFrameWriter
        ClassicRules --|> ARules
        
        ARules "" --> "1" IScoreCalculator : #scoreCalculator
        ARules "" --> "1" IPossibleThrowResultsRetriever : #throwResultsRetriever
        ARules "" --> "1" IFullScoreTableDetector : #scoreTableDetector
        ARules "" --> "*" AFrameWriter : #writers
```

We have created an abstract class `ARules` which takes as a parameter an interface of each of the specific rules stated above (`IFullScoreTableDetector`, `IPossibleThrowResultsRetriever`, `IScoreCalculator` and a collection of `FrameWriter`s). Thus, it defines methods that will simply call the interface method to solve the problem, which allows us to group our interfaces together and provide a central access point to the rules of the game that will be used in our application. It declares two abstract methods, one for the creation of the game, and the other for the way to use the writers to write a value onto a frame.
The concrete class `ClassicRules` implements the classic rules of bowling as we have detailed them so far, using 10-frame scoreboards, with each frame having two boxes except the last which has 3. Bowling rules and calculation scores are classic. It implements in a concrete way all the classic rules of bowling that we have defined and in this way our `ScoreTable` will only have a reference to these rules.

This then leaves the possibility for the user who wants to create his own bowling rules to use our extensible design by deriving from the `ARules` class and defining the classes that will carry out the actions defined in the previous interfaces.

## Package Score

```mermaid
	classDiagram
        class ARules {
            <<abstract>>
            +GenerateScoreTable()* IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)*
            +CalculateScore(scoreBoard: IList~AFrame~) int
            +UpdateLastFrame(scoreBoard: IList~AFrame~)
            +UpdateFromFrame(index: int, scoreBoard: IList~AFrame~)
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            +IsScoreTableComplete(scoreTable: ScoreTable) bool
            +IsFrameComplete(frame: AFrame) bool
        }
        class ScoreTable {
        	-/TotalScore: int
			+ScoreTable(rules: ARules) IList~AFrame~
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)
            +UpdateLastFrame()
            +UpdateFromFrame(index: int)
            +GetPossibleThrowResults(frameToAdd: AFrame, indexToAdd: int) IEnumerable~ThrowResult~
            +GetPossibleThrowResults(indexFrameToAdd: int, indexToAdd: int) IEnumerable~ThrowResult~
            +IsScoreTableComplete() bool
            +IsFrameComplete(frame: AFrame) bool
            +AreRulesEquals(rules: ARules) bool
        }
        class AFrame {
        	...
        }
        
        ScoreTable "" --> "1" ARules : -rules
        ScoreTable "" --> "*" AFrame : -/Frames
```

Finally, our `ScoreTable` class can be created by providing it with the rules (by dependency injection) which will be used for filling the table, calculating the scores, retrieving the results that can be used, detecting complete table, initialization and writing, etc.

In addition, it contains the collection of abstract frames as stated above which will constitute the final scoreboard.

This design makes it possible to create a table of scores simply by providing it with the rules that one wants to use the parameter. It then takes care of simply defining bounce methods that will be executed by the rules that we will have passed to it as a parameter.

It is ultimately this strategy that allows us to modulate our application and leaves the possibility of changing the rules of Bowling at any time.

## Package Players
    
This package focuses more on players who will be playing bowling games.

```mermaid
	classDiagram
		class Statistics {
            -scores: IList~int~
            -throwResults: IDictionary~ThrowResult, int~

        	-/NumberOfVictory: int
            -/NumberOfDefeat: int
            -/NumberOfGames: int
            -/BestScore: int
            -/Scores: ReadOnlyCollection~int~
            -/ThrowResults: ReadOnlyDictionary~ThrowResult, int~
            
            +/MediumThrow: int
            +/MediumScore: int
            
            ~AddGame(player: Player, game: Game) bool
            ~RemoveGame(player: Player, game: Game) bool
        }
        class Player {
            -/Name: string
            -/Image: string
            -/ID: int
            +Player(ID: int, name: string, image: string)
            +Player(name: string, image: string)
            +AddGameToStatistics(game: Game) bool
            +RemoveGameFromStatistics(game: Game) bool
        }
        class PlayerManager {
        	+PlayerManager(players: Player[])
            +AddSelectedPlayer(player: Player) bool 
            +AddSelectedPlayers(players: Player[]) IEnumerable~Player~
            +RemoveSelectedPlayer(player: Player) bool
            +ClearSelectedPlayers()
            +AddPlayer(name: string, image: string) bool
            +AddPlayer(player: Player) bool
            +AddPlayers(players: Player[]) IEnumerable~Player~
            +EditPlayer(name: string, image: string, id: int)
            +RemovePlayer(id: int) bool
            +RemovePlayer(player: Player) bool
            +GetPlayerFromID(id: int) Player
        }
    	class Game {
    		...
    	}
    
    	Player "" --> "1" Statistics : -/Statistics
        PlayerManager "" --> "*" Player : -/Players
        PlayerManager "" --> "*" Player : -/SelectedPlayers
        Statistics "" --> "*" Game : -/Games
```

We want to be able to see the profile of the players in our application, with their name, their profile picture. We also want it to be possible to have a more detailed game like in a master-detail, in order to have more information about the player. We think for example of detailed statistics that will allow the player to improve as well as the games he has played, in order to quickly find his scores.

First, we modeled a player with a `Name`, a profile picture `Image` and a unique identifier `ID` that will be associated with it. The number of assigned identifiers is memorized in the `Player` class, and this is also what makes it possible to generate a unique one when creating a player.

Each player will have `Statistics`. These statistics will be important to allow the player to see his evolution, because he will have to be able to see the number of games won (`NumberOfVictory`), the number of games lost (`NumberOfDefeat`), the number of games played in total (`NumberOfGames`). Each player will also have to be able to see his best score (`BestScore`) that he has made on all the bowling games he has made. He will also need to be able to see his score for all past games (`Scores`), as well as his average score for each game (`MediumScore`). He will also be able to consult the score he has made for each shot, for all the games (`ThrowResults`). This will allow him for example to see his average number of pins knocked down at each shot (`MediumThrow`) or his number of strikes or spears. This statistical data on the player will also contain all the games in which he participated (`Games`). Finally, the Statistics class has internal methods to allow the addition and deletion of games, which will have the effect of recalculating the player's data set.

This package contains several players, and it therefore contains its own manager, the `PlayerManager` whose role is to manage this collection of players. It will expose a read-only collection that will be accessible (`Players`). It also offers add methods to onboard new players to the app, a delete method that removes a player and all their data from their ID, and an edit method that allows a player to edit his profile picture and his name always from his ID.

It also provides another collection of players named `SelectedPlayers`. This collection corresponds to the players who will be selected by the user before launching a bowling game in the application (they will then be added to the game and the collection will then be emptied). In the same way, we then have methods for adding and deleting this collection, but also a method for emptying the collection. This leaves the possibility for a future user to completely empty this collection, but it should be noted that the real players are stored in the `Players` collection, the `SelectedPlayers` are only references to Players already contained in the `Players` collection.

Finally, this package is quite easy to understand, its use will revolve around the profile system and player statistics.
    
## Package Games

This package focuses primarily on managing bowling games.

```mermaid
    classDiagram
        class Game {
            -scores: IDictionnary~Player, TableScore~
            +GameStatusChanged: event EventHandler~GameStatusChangedEventArgs~
        	-/ID: int
            -/IsFinished: bool
            -/CreationDate: DateTime
            -/CurrentTurn: int
            -/CurrentPlayer: Player
            -/Scores: ReadOnlyDictionnary~Player, TableScore~
            +Winner : Player
            +Loser : Player
            
            +Game(rules: ARules, ID: int, players: IEnumerable~Player~, date: DateTime)
            +Game(rules: ARules, ID: int, players: IEnumerable~Player~)
            +Game(rules: ARules, players: IEnumerable~Player~)
            +Game(rules: ARules, scores: IDictionary~Player, ScoreTable~, finished: bool)
            +NextTurn() bool
            +GetPossibleThrowResults(player: Player, indexFrameToAdd: int, indexToAdd: int) IEnumerable~ThrowResult~
            +EditResult(affectedPlayer: Player, frameToReplace: AFrame) bool
            +AddResultToCurrentPlayer(index: int, throwResult: ThrowResult) bool
            +Finish()
            +OnGameStatusChanged(args: GameStatusChangedEventArgs)
            +OnGameStatusChanged(status: bool)
            -AddPlayers(players: IEnumerable~Player~, rules: ARules)
            -AddPlayer(player: Player, scoreTable: ScoreTable)
            -IsFrameCorrect(frame: AFrame) bool
        }
        class GameManager {
            +AddGame(rules: ARules, ID: int, players: IEnumerable~Player~) bool
            +AddGame(game: Game) bool
            +RemoveGame(id: int) bool
            +GetGameFromID(gameID: int) Game
            -CurrentGameStatusUpdated(sender: object, e: GameStatusChangedEventArgs)
        }
        class ScoreTable {
        	...
        }
        class Player {
        	...
        }
        
        Game "" ..> "" ScoreTable
        Game "" --> "*" Player : -/Players
        GameManager "" --> "*" Game : -/Games
        GameManager "" --> "0..1" Game : -/CurrentGame

```

We depicted above how we would calculate the scoreboard for a bowling game, however, we want our app to keep track of past games even after they are finished. So we had to model this game system.

We simply created a `Game` class. In order to allow players to see their scores individually, we used a dictionary to link a player to a scoreboard (`Scores`). Inevitably, the `Game` class then becomes coupled with our `ScoreTable` class but in this way, each player can very clearly find his performance for the part he has made, and can see that of the other players.
An important point with games is that they are immutable once completed. It is possible to add scores as the game progresses and also to edit a score if a player made a mistake. On the other hand, once the game is over, it is impossible to modify the scores. Similarly, once the game has started, it is impossible to add or remove players from the game, and a game will also keep the players who participate in the game in a separate collection (`Players`).
However, a game is not just about the scoreboard either, we wanted to allow users to see other data such as the `CreationDate` or the `CurrentTurn` and the `CurrentPlayer` (to know the progress in the game).
We also need to know if the game is over or not (`IsFinished`), because it will be possible in our application to have only one game in progress (being able to participate in several games at the same time would be strange).
In the same way as the players, the games will be identified by a unique identifier `ID`.

To create a game, you have to pass it the rules that will be used throughout the game. It is possible to create a game with possibly an identifier, but you can decide not to provide one and the game will then have a default identifier. finally, you have to give it the players who will participate in the game, knowing that the minimum required is one player to start a game.
We have made another constructor which makes it easy to create a part from another part. To do this, we pass the rules as a parameter, and a boolean indicating whether the game will be over or not. Finally, we pass it a player and scoreboard dictionary, which allows you to directly have an area already filled with scores (which was a real help for unit tests).

Finally, the Game class provides public methods for adding and updating the scoreboard. This class does nothing, but simply delegates these calls to the ScoreTable which will call the algorithms responsible for applying the Bowling rules. Checks are still carried out to ensure that it is not possible to modify the game if it is finished.

From a behavioral point of view, a game takes place as in real life. A player calls the `AddResult` method when he wants to enter his results, and if they are valid, he can then call the `NextTurn` method which will allow him to move on to the next player and therefore change turns. **Once the game is over, it will no longer be possible to change rounds and add results.** A player can only add a result if it is his turn and **if his result is valid (checks are made)**. To find out what types of results a player is entitled to put on a given box, he can use the `GetPossibleThrowResults` method which will return the results that he can place in his box.
At any time, even once all the players have added their results, any player can decide to edit the results that he has previously entered (therefore results already added). He can then place new information and call the `EditResult` method which will modify the frame he decided **if his modifications are correct**.
Finally, when the `Finish` method is called, **the game is marked as finished, editing becomes impossible, and the game is *archived*, and become read-only.**
The game has an internal class that describes a game status change event. This event is made public in the game and two methods allowing its invocation are included in the class. This event allows the GameManager to subscribe and be notified when a game changes state (and ends), and thus helps it to delete the current game (this system is explained in more detail below).

To keep all these games, we have implemented a `GameManager` class, which contains a read-only but accessible collection of all bowling games made (`Games`). In this manager, we find the `CurrentGame`. If a game is in progress, it will be stored in this property, otherwise the null value will be present. The current game will become null if no game is in progress, which also means that it is only possible at a time T to have only one game in progress. When the current game is over, the GameManager is notified via an event from the game itself which calls the `CurrentGameStatusUpdated` method. This has the effect of resetting the current set to null, allowing the creation of a new current set. 
This class simply provides methods for adding a new game to the existing games. It is also possible to end a started game (if it is not already finished), but also to delete a game from its ID. Finally, we can find a game from its identifier.

This package is one of the most complicated of this project, but it highlights the most important part of our application which concerns bowling games.

## Package Facade

This package focuses on detailing the facade that will allow our application to work, and which will be the entry point of our model.

```mermaid
    classDiagram
        class BowlingManager {
        }
        class PlayerManager {
        	...
        }
        class GameManager {
        	...
        }
        class ILoader {
        	<<interface>>
        	...
        }
        class ISaver {
        	<<interface>>
        	...
        }
        
        BowlingManager "" --> "1" PlayerManager : -playerManager
        BowlingManager "" --> "1" GameManager : -gameManager
        BowlingManager "" --> "1" ISaver : -saver
        BowlingManager "" --> "1" ILoader : -loader
```

As detailed previously, we modeled the system of players, score and game. But we currently have a `PlayerManager` and a `GameManager`. But we want to group our model, so that a single class can manage the internal logic of our application.

More details about `BowlingManager` [here](https://codefirst.iut.uca.fr/git/jeremy.tremblay/bowling-scorer/wiki/Persist)
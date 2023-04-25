# FrameModel
This project is also a part of our model contained in our solution, and the main model uses this project, because it defines classes that our model uses to operate.

We have separate this class diagram from our main model, because it has a different goal.  

Its role is to manage the mechanism of writing data in the frames of the scoreboard, which makes it possible to encapsulate the edition and thus to control the modifications which are carried out in the scoreboard.

## Global class diagram :

The AFrameWriter call the `AFrame`'s `WriteThrow` method to write in a slot. Any class in other assembly must extends `AFrameWriter` to write in a Frame slot. Thanks to this modelisation, olny Writers can write scores so every time a slot is written, we can apply rules and maybe reject the new value by using the `ForbiddenThrowResultException` class.

```mermaid
    classDiagram
        class AFrameWriter{
            #WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)
            +*WriteValue*(frame: AFrame, index: int, throwResult: ThrowResult)
        }
        class ClassicFrameWriter {

        }
        class ClassicLastFrameWriter {

        }
        class ForbiddenThrowResultException{
            +ForbiddenThrowResultException()
            +ForbiddenThrowResultException(message: string)
            +ForbiddenThrowResultException(message: string, innerException: Exception)
            #ForbiddenThrowResultException(SerializationInfo info, StreamingContext context)
        }
        class ThrowResult{
            <<enumeration>>
            NONE
            ZERO
            ONE
            TWO
            TREE
            ...
            SPEAR
            STRIKE
        }
        class AFrame{
    		<<abstract>>
            +/ID: int
            +/FrameNumberLabel: int
    		+/ScoreValue: int
    		+/CumulativeScore: int
    		#AFrame(frameNumberLabel: int, nbThrows: int)
            #AFrame(ID: int, frameNumberLabel: int, nbThrows: int)
    		~WriteThrow(index: int, throwResult: ThrowResult)
    		+CleanFrame()
            +Clone()* object
        }
   		class ClassicFrame{
            -CLASSIC_SIZE: int = 2
            -frameWriter: AFrameWriter
            +/IsSpare: bool
            +/IsStrike: bool
    		+ClassicFrame(frameNumberLabel: int)
            +ClassicFrame(ID: int, frameNumberLabel: int)
    		+ClassicFrame(frameNumberLabel: int, throwResult1: ThrowResult, throwResult2: ThrowResult)
            +ClassicFrame(ID: int, frameNumberLabel: int, throwResult1: ThrowResult, throwResult2: ThrowResult)
            +Clone() object
    	}
    	class ClassicLastFrame{
            -CLASSIC_LAST_SIZE: int = 3
            -frameWriter: AFrameWriter
    		+ClassicFrame(frameNumberLabel: int)
    		+ClassicFrame(frameNumberLabel: int, throwResult1: ThrowResult, throwResult2: ThrowResult, throwResult3: ThrowResult)
            +Clone() object
    	}
        class ThrowResultExtension{
            +ToChar(throwResult: ThrowResult)$ char
            +ToInt(throwResult: ThrowResult)$ int
            +ToThrowResult(value: int)$ ThrowResult
            +ToThrowResults(start: int, end: int) IEnumerable~ThrowResult~
            +IsThrowResultBetween(result: ThrowResult, start: int, end: int) bool
        }
        
        ThrowResultExtension "" ..> "" ThrowResult
        ClassicFrameWriter "" --|> "" AFrameWriter
        ClassicLastFrameWriter "" --|> "" AFrameWriter
        ClassicFrameWriter "" ..> "" ForbiddenThrowResultException
        ClassicLastFrameWriter "" ..> "" ForbiddenThrowResultException
        AFrame "" --> "*" ThrowResult : -/ThrowResults
    	ClassicFrame "" --|> "" AFrame
    	ClassicLastFrame "" --|> "" AFrame
        AFrameWriter "" ..> "" AFrame
```

## Package FrameWriterModel.Frame.ThrowResults

We first modeled the types of moves that a player could make through the `ThrowResult` enumeration (from 1 point to 9 points, while counting *strikes* and *spears*).
It contains all the possible results that can be obtained when we play bowling

```mermaid
    classDiagram
       class ThrowResult{
            <<enumeration>>
            NONE
            ZERO
            ONE
            TWO
            TREE
            ...
            NINE
            SPEAR
            STRIKE
        } 
        class ThrowResultExtension{
            +ToChar(throwResult: ThrowResult)$ char
            +ToInt(throwResult: ThrowResult)$ int
            +ToThrowResult(value: int)$ ThrowResult
            +ToThrowResults(start: int, end: int) IEnumerable~ThrowResult~
            +IsThrowResultBetween(result: ThrowResult, start: int, end: int) bool
        }
        ThrowResultExtension "" ..> "" ThrowResult
```  

To simplify the use of our enum `ThrowResult`, we have implemented a utility class named `ThrowResultExtension` which offers methods to convert integers to enumeration and vice versa.

Other methods also to generate a collection of `ThrowResult`s from two bounds or to know if a `ThrowResult` is in between two numbers.

## Package FrameWriterModel.Frames

Parts of the ScoreBoard, the *Frame* are used to store the app's score data as bowling format.

Then we implemented the *square* system in our application, they are represented by the `Frame` class. A `Frame` contains a set of `ThrowResult`s which correspond to the number of throws the player has on a particular *square* (stored in `NumberOfThrow`). We obviously find the number of this frame, as well as the score made on this one and the cumulative total of the score on all the previous frames (this is the number displayed at the bottom). 
Eventually this class represents something like this:  

<p align="center">
    <img src="images/schemes/frame.png">
</p>

The frames store throw results which are described just after, allowing to know the user's score according to his throw. These information is already explained and detailed in the main model [here](https://github.com/JeremyTremblay2/bowling-scorer/wiki/Model).

```mermaid
    classDiagram
        class AFrame{
    		<<abstract>>
            -/FrameNumberLabel: int
    		-/ScoreValue: int
    		-/CumulativeScore: int
    		#AFrame(frameNumberLabel: int, nbThrows: int)
    		~WriteThrow(index: int, throwResult: ThrowResult)
    		+CleanFrame()
            +Clone()* object
        }
   		class ClassicFrame{
            -CLASSIC_SIZE: int = 2
            -frameWriter: AFrameWriter
            +/IsSpare: bool
            +/IsStrike: bool
    		+ClassicFrame(frameNumberLabel: int)
    		+ClassicFrame(frameNumberLabel: int, throwResult1: ThrowResult, throwResult2: ThrowResult)
            +Clone() object
    	}
    	class ClassicLastFrame{
            -CLASSIC_LAST_SIZE: int = 3
            -frameWriter: AFrameWriter
    		+ClassicFrame(frameNumberLabel: int)
    		+ClassicFrame(frameNumberLabel: int, throwResult1: ThrowResult, throwResult2: ThrowResult, throwResult3: ThrowResult)
            +Clone() object
    	}

        AFrame "" --> "*" ThrowResult : -/ThrowResults
    	ClassicFrame "" --|> "" AFrame
    	ClassicLastFrame "" --|> "" AFrame
```

We have here an abstract Frame, which describe the base class that can store ThrowResults. A Frame can also clone himself (implements `ICloneable`).

From this modelisation, we have imagine two other frames used in the classic bowling rules : a `ClassicFrame` which represent a Frame with a capacity to store two results (like in a standard throw), and a `ClassicLastFrame` which grants the possibility to the player to do until 3 throws per frame. In the classical bowling rules, there is only one such a Frame, it is the last Frame of the scoreboard.

These frames have writers to specify how player results will be written in these frames.

## Package FrameWriterModel.Exceptions

Here we can found the `ForbiddenThrowResultException`. It is an expection thrown when we can't write a result in a slot because it broke the `AFrameWriter`'s rules.

```mermaid
    classDiagram
        class ForbiddenThrowResultException{
            +ForbiddenThrowResultException()
            +ForbiddenThrowResultException(message: string)
            +ForbiddenThrowResultException(message: string, innerException: Exception)
            #ForbiddenThrowResultException(SerializationInfo info, StreamingContext context)
        }
```

## Package FrameWriterModel.Writer
The writers apply rules when someone try to write a `ThrowResult` in a AFrame's slot. The only way to write a score is to use a `AFrameWriter`, they do some tests and controls on the given value and if this value is not suitable, throw a `ForbiddenThrowResultException`.

```mermaid
    classDiagram
        class AFrameWriter{
            #WriteValueInFrame(frame: AFrame, index: int, throwResult: ThrowResult)
            +WriteValue(frame: AFrame, index: int, throwResult: ThrowResult)*
        }
        class ClassicFrameWriter {

        }
        class ClassicLastFrameWriter {

        }

        ClassicFrameWriter "" --|> "" AFrameWriter
        ClassicLastFrameWriter "" --|> "" AFrameWriter
        ClassicFrameWriter "" ..> "" ForbiddenThrowResultException
        ClassicLastFrameWriter "" ..> "" ForbiddenThrowResultException
```

We have defined two Frame writers, which correspond to the two types of frames that we defined previously. The `ClassicFrameWriter` takes care of writing data to a `ClassicFrame` while ensuring that it is actually possible to write data to it. He will for example check that a strike is not placed in the first box or that a spare is indeed in the second box.
The `ClassicLastFrameWriter` takes care of the writing in the `ClassicLastFrame` which has special rules since it has 3 writing slots as described above. Its associated writer carries out additional checks, for example it ensures that a result can be placed in the last only if the player has made at least one strike or one spare before.

This encapsulation allows us to maintain data consistency in our model by ensuring that only valid and consistent results will be kept.

----------

If you want to know how this modeling was used in our main model, you can find all the details [here](https://github.com/JeremyTremblay2/bowling-scorer/wiki/Model).
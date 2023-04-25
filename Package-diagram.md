# Package diagram
In order to organize our project, we split it into separate packages. Each includes several classes that share similarities with each other and serve the same cause, the same objective.

> Note: If you want to see the full class diagram of this project, you can go [here](https://github.com/JeremyTremblay2/bowling-scorer/wiki/Model).  

In the below, you can observe a total of 5 packages. 

```plantuml
@startuml

title Packages diagram - Bowling Scorer

package "Model" {
}

package "FrameModel" {
}

package "Entity2Model" {
}

package "Entities" {
}

package "Business" {
}

package "UnitTests" {
}

package "Stub" {
}

package "FunctionnalTests" {
}

Model ..> FrameModel

Entity2Model ..> Business
Entity2Model ..> Entities
Entity2Model ..> Model

Entities ..> FrameModel
Business ..> Model

UnitTests ..> Stub
UnitTests ..> Model
UnitTests ..> FrameModel

Stub ..> Business

FunctionnalTests ..> Business
FunctionnalTests ..> Entity2Model
FunctionnalTests ..> Stub

@enduml
```

Each of these packages has its own logic, and each package also requires access to certain other packages to function properly (hence the dependency arrows). You can find a description of the usefulness and content of each package below.

## Model package

The purpose of this package is to group all the classes of the model of our application. It is he who will contain the internal logic of our tool, which will group the business classes that will contain the data that will be displayed / manipulated in Bowling Scorer. This is the heart of the project.  
You can find a more detailed class diagram on the model of our application [here](https://github.com/JeremyTremblay2/bowling-scorer/wiki/Model). It details the operation and role of each class, the diagram being divided into different packages.

## FrameModel package

In this package, we can found the IFrameWriter, her children and the AFrames. They are in another assembly to allow only the writers to write in a Frame. Thanks to this conception when someone want to write in a frame, he must use a IFrameWriter and apply the writing rules.

## UnitTests package

This test project will be focused on the unit tests of our application. Its purpose is to verify that the model has the expected behavior, as we would like to see it work. We make sure here to test portions of programs individually in order to detect bugs and / or regressions. The proper functioning of the tests will also be necessary to validate the project deliveries. To test the logic of our applications, the tests necessarily need to know the model. Unit tests also use the stub to verify the operation of the application.

## Stub package

The Stub is a fictional persistence system in our application that simulates data loading. It is actually data written in raw in a class that it instantiates, which makes it possible to obtain a first set of data for the first tests and displays in the application. We can then load some Bowling players and games to make sure that the application does what we ask of it. The stub instantiates model data, so it has a reference to it to be able to create instances.

## Business package

Contains the IDataManager, it is used to separate model and persist layer. The interest of this modelisation is that we can take the model from this project and use it in another place with another persist layer, the model in not dependant of the persist layer.

## Entities package

Contains all EntityFramework's entities like Players, Frames, ... The entities represents tables in the database, we can create some relations between this tables. We do it with the FrameEntity and the ThrowResult. We have implemented a One To Many, a FrameEntity contains many ThrowResultsEntitys.

## Entity2Model package

Contains extentions methods that are used to convert model instances to entities and reverse. It is very useful for any class that need to convert a Entity to a Model class and reverse. In Addition, this package participate to separate the Model package and the Persist package because the conversion is done here and not in the model. So, the model is independant of the persist layer.

## FunctionnalTests package

Fuctionnal tests with EntityFramework. We test the One To Many relation between Frames and ThrowResults, the Player persistance and another things like this. The utility of functionnal test is to make bigger tests than an UT, we don't test juste a method in a class, we test a global comportement of the program. Thanks to this we can see if there is some fuctionnal mistakes.


> This diagram will be modified in the future as the application progresses, because it still lacks essential things for Bowling Scorer to be operational: database but above all a mobile interface!

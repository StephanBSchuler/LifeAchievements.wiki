# Welcome to the LifeAchievements wiki!
This wiki ought to make you familiar with the nature of this endeavor.
You will find information about the intentions and plans, the general architecture as well as details about the structure of the code on the sub levels. 
Additionally, this wiki will detail what the user experience is intended to be like and how it may be improved in the future.
Like the application for the user, this wiki is meant to be engaging and inspiring.

Such a product is never finished.

# Long term goal
There is a need for guidance for many of us. We have an notion of what we want but no idea how to get there.
This application will be a way to help with this.
It is not meant as a mere way of tracking what has been achieved so far but also what needs to be done in order to get where you want to be. 

For example: The desire to become a fire fighter cannot be fulfilled unless you have proven until then that you can exert the necessary physical power. You need to have trained and successfully shown that you can handle all the equipment, that you know the basic and advanced facts about different kinds of fire and how to deal with them. 

Summed up: You need a list of things to check off before a more difficult thing can be attacked. LifeAchievements will provide you with the tools for planning, tracking and rewarding all this.

> The Road goes ever on and on

> Down from the door where it began.

> Now far ahead the Road has gone,

> And I must follow, if I can,

> Pursuing it with eager feet,

> Until it joins some larger way

> Where many paths and errands meet.

> And whither then? I cannot say. 

_(J.R.R. Tolkien)_

# Milestones

# Implementation
This chapter will give further details on the latest architectural plans for this piece of code.
It is mainly divided into the several layers that control the events from the user interface to the safely(?) tugged away data to the very end.

## GUI
For now there is no GUI, only text base console interaction. The plan is to provide a GUI, web based or for a smart phone, that gives you nice visuals, easy interaction and a rewarding experience. 

The GUI will consist of a login screen, achievement tree screen, user and person screen, reward screen and of course a generic options menu.

### Login Screen

### Achievements Tree Screen

### User and Person Screen

### Reward Screen

### Options Menu

## Process-Interfaces
Interfaces are provided to interact on the lower levels of the implementation from the GUI of your choice.
Should you plan to implement your own feel free to build on top of these interfaces.
For safety reasons the interfaces will only expose the top levels of the architecture, such as process layer, and will have no direct access to databases or other parts containing sensitive information.

## Processes
The process layer takes care of commands coming from the GUI through the process-interfaces. 
Here high level tasks will be taken care of with the use of services on the level below. 

Processes do not have any database related knowledge.

## Services
The service layer is the part of the architecture that has access to databases and other sensitive information. Services have database specific knowledge and can be approached by any process.

## Databases
Databases contain the bulk of information. Their main task is to securely handle stored information while only exposing the correct data to the service layer. Databases cannot be accessed from higher levels such as process or interface layer, and especially not from the GUI.

# 'Nice to have's

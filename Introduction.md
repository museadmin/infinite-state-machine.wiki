# Welcome to the infinite-state-machine wiki!

***

## Introduction

The reader who is familiar with Finite State Machines (FSM) will be aware that they are a great way of implementing event driven code when developing in even a simple procedural language like Bash or C. In fact the operating system of the computer you are using to read this web page is implemented as an FSM.

If you are unfamiliar with an FSM and how it works, it would be worth a quick detour to the [MUSE automation Framework Master SM](https://github.com/museadmin/muse/blob/master/muse_root/master/system/master). If you scroll down to line 379 you will see that the FSM consists of an infinite loop that contains 30 or so tests for action flags.

The FSM loops indefinitely until it processes a shutdown action, line 1103 shows the flag trap for a shutdown - SHUTDOWN_MUSE. If the flag is set, then the action is run; a shutdown message is sent to every slave, a timer to time out the response from each slave is created, and another action flag is set - CONFIRM_ALL_SLAVES_EXITED. 

The shutdown action also disables itself on line 1129 so that it doesn't run again and send out the shutdown messages twice. This is a common design pattern for FSMs. An action activates and then disables itself so that it only runs once, or runs when an external event triggers the action.

In this manner, MUSE launches slave FSMs on remote servers, communicates with them via a message Q, and then shuts everything down at the end of a run.


***


## Why an Infinite State Machine (ISM) rather than a Finite State Machine? 

The ISM uses [Convention over Configuration](https://en.wikipedia.org/wiki/Convention_over_configuration) to make the creation of state machines:

* Modular
* Faster
* More flexible
* More Accurate

While FSMs like MUSE are powerful, concise, and efficient at implementing event driven code, they are very much the thing that they are implementing. MUSE, for example, is a framework for securely sequencing tasks with elevated permissions on remote *NIX type servers.

If you want to write something else that implements a State Machine, you have to start from scratch. You could lift and shift some of the DLLs in MUSE and reuse them, but the core state machine itself would need to be built from scratch.

The raison d'etre for the ISM is to enable developers to plug-and-play "Action Packs" into a skeleton State Machine framework that express different features that they need, without having to reinvent the wheel every time they do so.

To this end, the ISM has been developed as a Java Object with two development paths in mind:

1. Import an existing public action pack to add functionality to your ISM.
2. Simplify the creation of new action packs to express unique functionality as required.

So the developer has the best of two worlds:

1. Speedy implementation of core functionality.
2. Speedy development of functionality unique to their own application.

Leaving the developer to decide if the unique action packs that they develop should be publicly available or privately hosted...

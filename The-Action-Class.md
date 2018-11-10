# Introduction

***
Each finite action that can be exercised by the Infinite State Machine (ISM) is expressed as a Java class that extends the parent class - com.github.museadmin.infinite_state_machine.common.action

Here is an example of the action - ActionConfirmReadyToRun from the package com.github.museadmin.infinite_state_machine.core.action_pack


	package com.github.museadmin.infinite_state_machine.core.action_pack;
	import com.github.museadmin.infinite_state_machine.common.action.Action;

	/**
	 * Action that verifies the state of the ISM and confirms
	 * we have booted up correctly and can now run
	 */
	public class ActionConfirmReadyToRun extends Action {

	  /**
	   * Confirm we've got through the bootstrapping process ok.
	   * and all BEFORE actions completed
	   */
	  public void execute() {
	    if (active()) {
	      if (beforeActionsComplete()) {
	        setState("READY_TO_RUN");
	        updateRunPhase("RUNNING");
	        deactivate();
	      }
	    }
	  }
	}

As you can see, the class extends Action, which contains many helper methods and is defined in the interface IAction.

## The execute method
The developer is primarily interested in the execute() method when developing an action. It is here that your action will execute its code if activated. Notice that the first line of code in the method is a conditional statement that checks of the Action has been activated.

The active() method queries the control database to see if the action is flagged to run in the current run phase and also to see if it's "Active" flag is set to true.

### Run Phase
Note that there are a number of run phase phases that the ISM can be in:

* STARTING
* RUNNING
* NORMAL_SHUTDOWN
* EMERGENCY_SHUTDOWN
* STOPPED

An action is associated with a run phase from that list, or a phase of ALL, (Not recommended). Normally, the developer will be using RUNNING when developing a new action. This assures that the action will not fire until the ISM has fully booted up and has completed all actions that have the word **Before** in their name.

The core action ActionConfirmReadyToRun is a system action that confirms this has happened before putting the ISM in a run state of RUNNING.

The conditional line:

    if (beforeActionsComplete())

checks that all actions that have a name containing **Before** in their name are run and completed before returning true.

Likewise, all actions with the word **After** in their name must complete before the ISM shuts down and exits.

You can see that the execute method, when active and after all before actions have run, switches the run state to RUNNING, the ISM state to READY_TO_RUN and then it deactivates itself to prevent it executing multiple times.

This is typical behaviour for an action. Some actions however, always run and never deactivate themselves, such as the action - ActionCheckForNewMessages – which checks the inbound directory for new message files and then copies them into the control database for processing. 
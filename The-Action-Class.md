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
Note that there are a number of run phase states that the ISM can be in:

* STARTING
* RUNNING
* NORMAL_SHUTDOWN
* EMERGENCY_SHUTDOWN
* STOPPED

An action is associated with a run phase from that list, or a phase of ALL, (Not recommended).


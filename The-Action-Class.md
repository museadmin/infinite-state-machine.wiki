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

As you can see, the class extends Action, which is defined in the interface IAction:

	public interface IAction {
	  void execute();
	  void activate(String actionName);
	  Boolean active();
	  Boolean afterActionsComplete();
	  Boolean beforeActionsComplete();
	  void insertProperty(String property, String value);
	  void setDataAccessLayer(DataAccessLayer dataAccessLayer);
	  void setRunRoot(String runRoot);
	  String queryProperty(String property);
	  String queryRunPhase();
	  void setState(String stateName);
	  void updateProperty(String property, String value);
	  void unsetState(String stateName);
	}


# Potential Applications for the Infinite State Machine

***
# The Brain as an Event Handler

You can think of the Infinite State Machine (ISM) in the same way as a central nervous system. A brain is an event handler for multiple different transducers that send messages to it in a common format for handling. So, although they are sensing different things, such as touch, sound, taste and so on, they are communicating that information in a common format back to the brain for handling.

![The Brain as an Action Hub](https://github.com/museadmin/infinite-state-machine/blob/master/src/main/resources/BrainAsActionHub.png)

The brain knows that a given message is a sound if it comes from the ear, and a taste if it comes from a taste bud and so on. So while the messages all have a common format – nerve impulses – they are interpreted correctly because they are from a known source.

Referring to the above analogy, the ISM is intended to not only be the brain, but also each transducer...

***

# The Internet of Things (IOT)

My first thought for a suitable application for the ISM would be in the IOT. If you have a distributed network of devices that you need to manage, then it would make sense to have a common application speaking in a common format on all of the nodes and also the central 'Brain' or Event Handler.

If each device is running Java, then they can each have their own ISM running with the appropriate action packs to fulfil their functionality. While they are all communicating events back to the central brain in a common format.

## An example Use Case

A good example would be a supermarket that is trying to manage an estate of freezers / chillers etc. These will typically remain powered on 24/7 and over the course of a year will consume a considerable amount of power.

All of them of course will have individual thermostats fitted that switch them off when the contents of the freezer or chiller are at the desired temperature. These thermostats will switch the power on and off at seemingly random times of day in direct response to rising and falling temperatures...

But what if the supermarket wants to switch its freezers off at a _specific_ time of day? Perhaps they have an arrangement with their energy supplier that gives them a significant discount if they switch off their equipment at peek demand times.

This could be implemented as an ISM running on an IOT device:



In this scenario, the Supermarket's central ISM would need to send a message to each device at the correct time to switch off the equipment, and the energy supplier would also need to be able to verify that the equipment had indeed been switched off for the period in question.

If each node were an IOT device, then it would be a simple matter for the supermarket central controller to switch the equipment on and off, while the energy supplier could have permission to call each node and send a message requesting a status update to confirm that the device was switched off.

Because of the modular nature of the network, it would be possible to chain ISMs in any way desirable:


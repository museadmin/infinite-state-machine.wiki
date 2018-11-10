# Potential Applications for the Infinite State Machine

***
# The Brain as an Event Handler

You can think of the Infinite State Machine (ISM) in the same way as a central nervous system. A brain is an event handler for multiple different transducers that send messages to it in a common format for handling. So, although they are sensing different things, such as touch, sound, taste and so on, they are communicating that information in a common format back to the brain for handling.

![The Brain as an Action Hub](https://github.com/museadmin/infinite-state-machine/blob/master/src/main/resources/BrainAsActionHub.png)

The brain knows that a given message is a sound if it comes from the ear, and a taste if it comes from a taste bud and so on. So while the messages all have a common format – nerve impulses – they are interpreted correctly because they are from a known source.

Referring to the above analogy, the ISM is intended to not only be the brain, but also each transducer...

***

# The Internet of Things (IOT)

My first thought for a suitable application for the ISM would be in the IOT. If you have a distributed network of devices that you need to manage, then it would make sense to have a common application speaking in a common format at all nodes.

If each device is running Java, then they can each have their own ISM running with the appropriate action packs to fulfil their functionality. 


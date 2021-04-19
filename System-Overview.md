# System Overview

Box of Hope as a product serves as a great place to store your face mask when you are home. We recommend placating it by your front door or a dresser, so you can easily take the mask with you as you are about to leave the house. 

It consists of 3 components and each fulfils its key function: `api`, `webapp`, and `io_server`. 

## `io_server`

This is the C++ embedded program that actively runs on the Raspberry Pi. This system controls the door switch, NFC reader, etc.

More documentation about `io_server` can be found [here](https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/io_server/README.md).

The physical hardware electronics arrangement is described in the [Hardware Setup Page](https://github.com/iwishiwasaneagle/boxofhope/wiki/Setup---Hardware).

### UV Light

The UV LED is used for disinfecting the mask. The sterilization process starts once the door switch detects that a door has been closed and the NFC reader detects that there is an NFC tag present. 

### Door Switch

Due to the harmful effects of UV light on humans when exposed for longer periods of time, a failsafe switch is implemented. The door switch does not hence only sense when a mask is take out, but also immediately stops the sterilization process, if in progress. 

### NFC Reader 

A tag needs to be placed onto a facemask - either sewn or glued on. The NFC reader then reads the tag through the cloth of the face mask one it is placed onto the hook on the inside of the box. 

This enables the system to keep track of what mask is inside the box. If needed, a box with multiple spots (hooks) for masks and NFC readers can be created - ideal for larger households. 

## `Webapp`

The **self-hosted** webapp handles the subscriptions with `PushSubscription` service workers. This allows the webapp to be hosted **locally** only (no port-forwarding) preventing possible vulnerabilities. Through this [`Push API`][pushnotif], the local server can send notifications via the browsers externally hosted domain ensuring users ALWAYS receive the messages.

The webapp shows the real-time status of the box, such as whether the door is open, and whether a mask is placed inside. Additionally, these states are stored and plotted on a graph over a time window - for data fanatics. 

Additionally, the webapp handles the notifications. There are two types:
1. Forgotten mask: notifies you when you leave the house without a mask. The is user home state detection is done by making the assumption that the user (a geek) carries a mobile phone or some other WiFi-enabled technology on them. Ergo, the user is home if the portable device's IPv4 address is on the same network.
1. Washing reminders: After a mask is taken out 3 times, a notification to wash the mask thoroughly (in a washing machine) is provided, as especially consumer-grade UV LEDs cannot remove all germs. 

More documentation about `webapp` can be found [here](https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/webapp/README.md).

[pushnotif]: https://developer.mozilla.org/en-US/docs/Web/API/Push_API

## `API`

The RESTful API handles HTTP requests, allowing communication between the server and the client. Four schemas are contained within the API: `masks`, `states`, `settings` and `notifications`. This API requires no authentication.

More documentation on the `api` can be found [here](https://github.com/iwishiwasaneagle/boxofhope/blob/917b0843819b291c59422c5bb40f5cc67c7b6ab7/api/README.md).
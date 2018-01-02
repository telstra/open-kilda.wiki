## General overview
Simulator is a separate storm topology that performs the role of the speaker (floodlight) and has the following functionality:
* _create topology_
* _add/modify switch/port/isl_
* _clear up current topology_
All communication is done by kafka messaging with pre-defined message format ([more details](https://github.com/telstra/open-kilda/wiki/_new#message-structure)).

## Design solutions.
Simulator is listen two kafka topics:
* _kafka.topic.speaker_ -
This topic contains all messages for floodlight and simulator processes them to execute his own functions. 
* _kafka.topic.simulator_ -
To that topic should be send all commands for simulator (i.e. create topology)

## Message structure
All types of expected messages are listed in `org.openkilda.messaging.simulator` package. Commands and models are located in the relevant subdirectories.

## Creation of atdd with simulator

## goal

Current situation:

* no journal (despite the fact that the tab is present in the UI)
* alerts work, but badly implemented (old XML format) and is not extensible
* notification for the GUI is no longer working

Goals are:

* provide an event management layer that can be used for both the gui and the agents
* unify antivirus internal events
* make events persistent

## event types

Event types are currently (not limitated):

* detection event (both real-time and on-demand)
* bases update
* real-time protection enabled/disabled
* on-demand scan started/finished
* quarantine in/out

## event persistence

sqlite?

## event in rest api

Events can be easily converted into JSON and sent to clients.

Same problem as for scan: events are asynchronous, there is no way for the server to push events to the clients apart Comet like stuff (see http://www.ibm.com/developerworks/library/wa-reverseajax1/)



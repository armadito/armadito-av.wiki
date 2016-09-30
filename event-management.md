## goal

Current situation:

* no journal (despite the fact that the tab is present in the UI)
* alerts work, but badly implemented (old XML format) and is not extensible
* no other event types than alerts (for instance bases update...)
* notification for the GUI is not working on linux

Goals are:

* provide an event management layer that can be used for both the gui and the agents
* unify antivirus internal events (detection, on-demand, quarantine, bases, others...)
* make events persistent: mandatory because the antivirus can crash, the agents may be not present all the time etc

## event types

Event types are currently (not limitated):

* detection
* on-demand scan
* real-time protection
* bases update
* quarantine in/out

## event base class

* event_date(timestamp): when the event was generated
* message(string): event specific message
* event_id(string or int): a unique id for event

## event classes

This describes the event subclasses.

### detection event

both real-time and on-demand

* path(string): the file path
* context(enum real-time, on-demand): the context in which detection occured
* on_demand_id(string or int): the id of the on-demand scan which triggered this detection if context is on-demand
* scan_status(enum undecided clean ignored suspicious white_listed malware ...): the file scan status
* module_name(string): the module that generated the detection
* module_report(string): the module report, usually a virus name

### on-demand scan event

* start_date(timestamp): the time at which the on-demand scan was started
* duration(timestamp): the duration of the scan
* path(string): the root path of the scan
* status(enum in_progress, canceled, completed): status of the scan

### on-demand progress event

* scan_id(long int, pointer): the on-demand scan to which its belongs
* progress(int): the current progress

Note: this event is not persistent

### real-time protection

* enable(boolean): is protection enabled?

Note: only generated when protection changes

### bases update

TBW

### quarantine

TBW

## event persistence

Events are made persistent in a sqlite database.

### database schema

The inheritance (event base class and event classes) is made with a single table and a discriminator field (a small int). 

### database purge

## event in rest api

Events can be easily converted into JSON and sent to clients.

Same problem as for scan: events are asynchronous, there is no way for the server to push events to the clients apart Comet like stuff (see http://www.ibm.com/developerworks/library/wa-reverseajax1/)



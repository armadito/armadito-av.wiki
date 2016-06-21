### Armadito project roadmap

#### very short term

These items are for next release, due 11 july 2016

* Build windows dependencies in Debug and Release configuration and generate a new zip
* Windows/VisualStudio: compile modules separately from the main solution
* Windows: create a single installer

#### short term

* GUI: see [[WebGUI]]
* GLPI integration with fusioninventory agent
* databases update with signed content
* setup a databases server for distribution
* reimplement quarantine on linux
* GUI : journal, display and modify configuration
* libcore : change architecture w.r.t. builtin modules
* remove glib dependency
* scan archives
* Fix memory leaks in each modules by using valgrind
* Fix anything based on community remarks

#### medium term
 
* module H1: full rewriting from scratch
* YARA : add a YARA module, compare with clamav
* improve architecture w.r.t. privileges ("no scan as root")
* reduce memory footprint

#### long term
* Add module notation tools focusing on performances and results
* Add a module specialized on .net malware detection
* Add a module specialized on Android malwares detection
* Add any other experimental analysis tool as a possible module
* **All ideas are welcomed !**



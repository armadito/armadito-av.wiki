### Armadito project roadmap

#### very short term

These items are for next release, due 11 july 2016

* recompile windows dependencies in Debug and Release configuration and generate a new zip
* Windows/VisualStudio: compile modules separately from the main solution
* Windows: create a single installer

#### short term

* GUI: see [WebGUI](https://github.com/armadito/armadito-av/wiki/WebGUI)
* update bases with signed content
* setup a bases server
* reimplement quarantine on linux
* GUI : journal, display and modify configuration
* libcore : change architecture w.r.t. builtin modules
* remove glib dependency
* scan archives

#### medium term
 
* module H1: false positives, memory leaks (?), improve code quality
* YARA : add a YARA module, compare with clamav
* improve architecture w.r.t. privileges ("no scan as root")


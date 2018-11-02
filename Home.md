# Background
Any switch connected to an Arduino pin may "bounce".  What this means is that when the switch is opened or closed, there is a period of time when the pin may fluctuate between "High" and "Low" before settling into its final state.  

Insert example here...  


This can be solved in hardware multiple ways...one simple solution is to use a hardware circuit with a resistor and capacitor.  See "Resources" for more info on those solutions.  Debouncing can also be done in software.  This library provides a mechanism for doing so.


# Usage



# Resources
* [A debouncer circuit calculator](http://protological.com/debounce-calaculator/)
* [Good, but advanced, writeup on deboucing theories](http://www.ganssle.com/debouncing.htm)

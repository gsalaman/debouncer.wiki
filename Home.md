# Background
Any switch connected to an Arduino pin may "bounce".  What this means is that when the switch is opened or closed, there is a period of time when the pin may fluctuate between "High" and "Low" before settling into its final state.  

Insert example here...  


This can be solved in hardware multiple ways...one simple solution is to use a hardware circuit with a resistor and capacitor.  See "[Resources](https://github.com/gsalaman/debouncer/wiki/Resources)" for more info on those solutions.  Debouncing can also be done in software.  This library provides a mechanism for doing so.


# Usage
The debouncer library defines a new object type, **Debouncer**.  Each **Debouncer** is associated with a specified Arduino pin.  Example:  

`#define BUTTON_PIN 10  // pin 10 connected to our button we want to debounce`  
`Debouncer debounceButton(BUTTON_PIN);`  

By default, this library uses a debounce time of 50 ms.  


Normally, you'd read the pin as follows:  

`int pinValue;`  
`pinValue = digitalRead(BUTTON_PIN);`  


Instead, to read the debounced verion, use:  

`pinvalue = debounceButton.read();`  






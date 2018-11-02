# Background
Any switch connected to an Arduino pin may "bounce".  What this means is that when the switch is opened or closed, there is a period of time when the pin may fluctuate between "High" and "Low" before settling into its final state.  

Insert example here...  


This can be solved in hardware multiple ways...one simple solution is to use a hardware circuit with a resistor and capacitor.  See "[Resources](https://github.com/gsalaman/debouncer/wiki/Resources)" for more info on those solutions.  Debouncing can also be done in software.  This library provides a mechanism for doing so.


# Usage
The debouncer library defines a new object type, **Debouncer**.  Each **Debouncer** is associated with a specified Arduino pin.  Example:  

`#define BUTTON_PIN 10  // pin 10 connected to our button we want to debounce`  
`Debouncer debounceButton(BUTTON_PIN);`  

By default, this library uses a debounce time of 50 ms.  

If you want a different time, you can specify that when creating the **Debouncer**:  

`Debouncer debounceButton(BUTTON_PIN, 10);  // Use a 10 ms debounce time`  
 


Normally, you'd read the pin as follows:  

`int pinValue;`  
`pinValue = digitalRead(BUTTON_PIN);`  


Instead, to read the debounced verion, use:  

`pinvalue = debounceButton.read();`  

# So what's happening inside?
The read function is remembering the last state of the pin we specified when creating the **Debouncer** object.  
If that value has changed from its last state, the read will:
* return the old value if it hasn't stayed in the new state for long enough
* return and store the new value if it has stayed in the new state for long enough  

## State Machine Picture
pic goes here

## Some examples:  
### Clean transition
Insert pic here  
### Simple Bounce
Insert pic here
### Bounce up and down
Insert pic here

## Notes to advanced users
This implementation does *NOT* do multiple reads of the pin before returning the value.  As such, if the reads happen at a rate slower than the debounce time, the pin will effectively NOT be debounced and you will have a one-read delay.  (although the fact you are reading slower may mean the pin doesn't need to be debounced at all...)  
###
In addition, you can get more information on the interal bounce times of a given pin by turning on debug (via calling debug with true).
###
This does Serial prints to show any transitions on the line, marking when those transitions started, and whether we have any bounces on the line.  
###
This can be turned off by calling debug with false.


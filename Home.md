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

## So what's happening inside?
The read function is remembering the last state of the pin we specified when creating the **Debouncer** object.  
If that value has changed from its last state, the read will:
* return the old value if it hasn't stayed in the new state for long enough
* return and store the new value if it has stayed in the new state for long enough  

Some examples:  
### Clean transition
Insert pic here  
### Simple Bounce
Insert pic here
### Bounce up and down
Insert pic here

## A confusing bit
It's important to note that the read function only does a single read of the pin.  Some sofware implementations will do multiple reads, and only return the value of the pin AFTER any debounce time has happened; this implemenation does not do that.  As such, the user is responsible for making sure enough reads happen to ensure a proper debounced value.  Put another way, make sure you are calling the read multiple times inside of the debounce time.  


Usually, that's not an issue...for example, if you are doing a read inside of the main loop, and that loop is running frequently (at the Arduino's 16 MHz clock), you'll get MANY reads inside of the 50 ms time.  However, if your loop has a 100ms delay in it, subsequent reads will always 



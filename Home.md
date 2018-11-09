


# Background
Any switch connected to an Arduino pin may "bounce".  What this means is that when the switch is opened or closed, there is a period of time when the pin may fluctuate between "High" and "Low" before settling into its final state.  

Insert example here...  


This can be solved in hardware multiple ways...one simple solution is to use a hardware circuit with a resistor and capacitor.  See "[Resources](https://github.com/gsalaman/debouncer/wiki/Resources)" for more info on those solutions.  Debouncing can also be done in software.  This library provides a mechanism for doing so.


# Usage
The debouncer library defines a new object type, **Debouncer**.  Each **Debouncer** is associated with a specified Arduino pin.  Example:  

`#define BUTTON_PIN 10  // pin 10 connected to our button we want to debounce`  
`Debouncer debounceButton(BUTTON_PIN, HIGH);`  

Note that the initial state of the pin needs to be specified...in this example, pin 10 was configured with a pull-up resistor, and therefore it's default state is "HIGH".  This corresponds to the following code in "setup":  
`pinMode(BUTTON_PIN, INPUT_PULLUP);`

By default, this library uses a debounce time of 50 ms.  

If you want a different time, you can specify that when creating the **Debouncer**:  

`Debouncer debounceButton(BUTTON_PIN, HIGH, 10);  // Use a 10 ms debounce time`  
 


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

Some examples:  
## Normal case, no bounce
![bounce simple](https://user-images.githubusercontent.com/43499190/47939653-b314e680-dead-11e8-9266-bea2191477f4.jpg)  
This is the normal flow.  The pin is high on the first read, and since it already was high, the read function returns high.  


When the pin goes low, any reads before our debounce time expires (50 ms in this example) will return high.  Only AFTER the pin stays low for 50 ms will the read return low.

## Simple Bounce
![bounce input](https://user-images.githubusercontent.com/43499190/47939656-b4deaa00-dead-11e8-84ee-5996646b8520.jpg)  
This is a standard bounce example.  The pin was high, does a bounce between low and high, and then stays low. 
* The first read (the black arrow) happens with the pin high, and returns high.
* The next read (the blue arrow) occurred right after the pin dropped low.  Since we haven't been low long enough, we read it as a high still.
* Now the pin "bounces" high again. If we read it here, we'll return high.  (We weren't low long enough to warrant the pin's state to have gone "low")
* Next, the pin goes low.  Like the previous example, reads here (green arrows) will return "high" until...
* We've been in the low state long enough (50ms), and thus we can return a "low". (black arrow again)
## State Machine Picture
![debounce_state](https://user-images.githubusercontent.com/43499190/47939659-b60fd700-dead-11e8-8390-3db307c810ea.jpg)
## [Notes To Advanced Users](https://github.com/gsalaman/debouncer/wiki/Advanced-Notes)
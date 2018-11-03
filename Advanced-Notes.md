The initial state of our pin is set in the constructor...therefore you do not need to specify whether the pin is active high or active low.
###
This implementation does *NOT* do multiple reads of the pin before returning the value.  As such, if the reads happen at a rate slower than the debounce time, the pin will effectively NOT be debounced and you will have a one-read delay.  (although the fact you are reading slower may mean the pin doesn't need to be debounced at all...)  
###
The Debouncer internally counts how many "bounces" we've had; you can use the `getNumBounces();` method to retrieve that count.  This provides a way to see if the Debouncer is actually necessary.  Note that we currently cap out the value of getNumBounces at 999...two reasons:
* First, we don't want the integer to roll-over (although that's much bigger than 999)
* Second, we will sometimes be using this on an LCD display.  Capping at 999 means we only need to reserve 3 digits.
###
In addition, you can get more information on the interal bounce times of a given pin by turning on debug (via calling debug with true).
###
This does Serial prints to show any transitions on the line, marking when those transitions started, and whether we have any bounces on the line.  
###
This can be turned off by calling debug with false.
###
A sample client can be found [here](https://github.com/gsalaman/debouncer_client)
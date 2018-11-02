The initial state of our pin is set in the constructor...therefore you do not need to specify whether the pin is active high or active low.
###
This implementation does *NOT* do multiple reads of the pin before returning the value.  As such, if the reads happen at a rate slower than the debounce time, the pin will effectively NOT be debounced and you will have a one-read delay.  (although the fact you are reading slower may mean the pin doesn't need to be debounced at all...)  
###
In addition, you can get more information on the interal bounce times of a given pin by turning on debug (via calling debug with true).
###
This does Serial prints to show any transitions on the line, marking when those transitions started, and whether we have any bounces on the line.  
###
This can be turned off by calling debug with false.
###
A sample client can be found [here](https://github.com/gsalaman/debouncer_client)
Welcome to the Drok-Juntek-on-steroids wiki!

### **2021-03-19    techcolab**
Updated to Rev 0.2

### **2021-03-19    rin67630**
Nice job! Thanks.

I am still not sure if pin 3 from J1 is really free on all converters.
Could you possibly provide a solder bridge to connect R3 either to pin3 or to the resistor?
That resistor is R2 on the silk, but R2 exists elsewhere, it should probably be named R34.

I can also provide a more precise software variant using INA226 or INA3221 modules to sense voltage and current.
It's I2C connector is +3.3V, GND, SCL, SDA.
Could it be possible to keep that pin arrangement?

This is also the pin arrangement for an ADS 1115 precision ADC module. 
I am really pissed off by the crappy own ADC of the ESP32. 
On the Juntek and with a limited voltege range 5..20V it's halfway usable but with a Drok and a voltage range up to 60V the voltage resolution (translated to 0..1V) becomes miserable.
Using an ADS 1115 
https://www.aliexpress.com/item/4000029496721.html
would bring a much cleaner operation. 
We could get rid of the bias circuitry and all my workarounds in software and make it working OOB without calibration.
What do you think about that?
Regards

### **2021-03-19@19:00    techcolab**
You've lost me on the resistor(s) around J1-3. I've use my own numbering incase you didn't notice. Double-digits are where a sub-set of components is repeated for each channel (bias circuitry). KiCAD won't let you have multiple components with the same ID.  There's only one R2 in my schematic & PCB. Could you review & explain in more detail?

Only 60V?  My BST900W (same controller board as B3603) goes up to 120V!  
Swapping I2C pins is no problem.  I love I2C - so many cheap modules!  But modules are not as neat as onboard circuitry.

Do you have a preference between THT (through hole) & SMT (surface mount)?  Were you thinking of this as a solder-at-home kit or fully populated board ready for the user to plug in their ESP32?

Also, check out the J1-3 on the bottom board at https://github.com/baruch/b3603

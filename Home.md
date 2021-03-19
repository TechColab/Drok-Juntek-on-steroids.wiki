Welcome to the Drok-Juntek-on-steroids wiki!

2021-03-19    Phill
Updated to Rev 0.2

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
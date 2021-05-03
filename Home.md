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

### **2021-03-19    rin67630**

Finally i would like to switch to V2.0 using an additional I2C 16bit, 4 channel ADC  ADS1115.  
With this module, conveniently placed under the TTGO, everything becomes MUCH easier.

This new solution uses less components, is easier to solder on a prototype, will be much more precise, factory calibrated and the measuring ranges can be determined/changed by software.

 ## Bill of materials

- Juntek DSP 3606 / Drok 
- TTGO ESP32 TFT board
- ADS1115 external ADC board
- 4 x 6 cm prototyping board
- pin male / female pin headers
- 1 x 100 k resistor
- 1 x 5,6M resistor to measure up to 58V Vin
- 2 x 68 k resistors
- 1 x 470uF 16V chem capacitor **

![image](https://user-images.githubusercontent.com/14197155/111845232-bbe2a780-8904-11eb-99dd-2d354bb2c001.png)  

With this solution almost all the upper GPIO pins remain free and one could use them to provide a local control interface.  

I made previously some experiments (and have code to recycle with touch pads and also control over an IR remote.  

I will now edit the new schematic, wire the new prototype and adjust + test the software.   
Please stand by for a couple of days until I have tested the new design.  

V1 with the internal bad ADCs remains an option, but will be soon deprecated.  

Regarding PCB choices, old style TTH is more accessible for many people, scared by SMD soldering.   
They are more likely to have the old style TTH components at hand.  

I still think that an option to solder on a protoboard is a plus: many people have them in a drawer and can immediately start soldering.

P.S. I had a closer look at your JPG.
I did not notice the "1" from R 21, my mistake.

So my corrected sentence is now:
Could you possibly provide a solder bridge to connect R31 either to pin3 or to the resistor R2? (which could have been renamed R34 to keep consistent with your numbering scheme).

I remains that Pin3 of J1 is only 100% free on a Juntek, so an option to get the input voltage feed-back elsewhere  with no connection to Pin3 of J1 must be given.

P.P.S. 
"Only 60V? My BST900W (same controller board as B3603) goes up to 120V!"

Here it's you who made the mistake: i was speaking of the INPUT voltage measured.
The BST900W is a boost converter with 60V input max and it can boost up to 120V output.

The output voltage  divider to measure is already done by the motherboard, which delivers a reduced (normalized) feed-back voltage 0..2,5V on pin 2 of J1.

By the way: 120V DC is a murdering voltage! it can maintain sparks up to 30cm and kills you much radically than 110V/240V AC.
But I suppose you know...

### 2021-03-20 techcolab
Doh! You're right about the input vs output voltage.  Shame they don't put the Vin_sense through a voltage divider on the main board.
New "TestPoint" hole for flying-wire to Vin_sense.  I'll hold off doing any more until you've completed testing on the final version.
Regards.

### **2021-03-20    rin67630**
Just a few remarks regarding your KiCad files.
The brand of the motherboard is Juntek and not "Junket". Albeit the project is a funny trip... :-) 
But more important: 
1) on my Drok, your J2 header will horizontally be conflicting with the big capacitor of some Drok motherboards. Vertically it will conflict with the TTGO. I had to cut-off the upper right corner of my prototype.  
![image](https://user-images.githubusercontent.com/14197155/111861640-3e448900-8950-11eb-919c-7a8beb4234f4.png)  
You are pretty constrained on every edge excepted the lower edge.  
2) I suppose that KiCad will not let you plan horizontal capacitors: the 470uF cap just fits horizontally behind the TTGO as i have placed it on the proto.  
![image](https://user-images.githubusercontent.com/14197155/111861373-0b999100-894e-11eb-9e43-16fa2c38d2ef.png)  
Well, one could use a smaller flat cap, but they are not common.
Regards.

P.S. I have studied a couple of forks from the first project from Baruch. This one is for a BST900 booster.
[BST900 fork from Baruch.](https://github.com/andredemari/BST900)
That gave me some additional information about the pins of the control connector.

Anyhow the approach to replace the ST controller by an ESP32 seems preferable. You always can revert to the original.

### **2021-03-21 techcolab**
The PCB physical outline is in yellow with rounded corners.  The white outline show the size of my PSU's daughter board. 
I will try to add an appropriate corner cut-out.  A pic of the proto board in. situ, taken form directly above may help. 
Also a pic &/ dimensions of your PSU's original daughter board, in situ from directly above.  Ta.
I oriented the legs & kept space to the side of the big cap to allow it to lie down (to its left so it doesn't stick out to the North). I'm sure there may be some KiCAD libraries to display a cap like this, or one could be created. If someone else can do that then great.
I also don't know how to get KiCAD to just show an unpopulated connector so take the 2 4-pin headers as just a suggestion.

### **2021-05-03 techcolab**
Tidy I2C bits so pin order matches DFRobot (pinout preferred by rin67630).  Routed I2C traces to make it fairly easy to use other I2C pinouts.
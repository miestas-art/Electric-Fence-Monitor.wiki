# Diagram of sensor
<img width="800" alt="HV sensor" src="https://github.com/user-attachments/assets/21f1a940-b849-4d74-b184-92f7e6a35ec3" />

* The TVS diode direction is important - the striped side (cathode) should be connected to the ESP32 ADC pin, and the non-striped side (anode) should be connected to ground. This orientation ensures it will "clamp" any positive voltage spikes above 3.3V, safely diverting them to the ground and protecting ESP32.

* Placing the 1µF capacitor in parallel with the 40kΩ resistor chain will smooth out the voltage peaks and provide a more stable reading for the ESP32.

* Ground is a separate 2m or longer metal (galvanized or stainless steel) rod driven into the ground (at least 10m away from any other grounding system). It should not be a fence post.

* High voltage wire must be at least 2cm away from any sensor components, metal parts (except 200MΩ resistor to which it connects). 

* Given fence voltage of 14.5 kV expected voltage on ADC pin is 2.9V (in perfect conditions)
<img width="500" alt="output voltage calculation" src="https://github.com/user-attachments/assets/0ea9e699-ad8e-427c-a5a2-9ed2edd5406f" />

* For a 10kV fence output will be 2.0V and for 5kV fence - 1.0V. To get better resolution for such lower voltage fences, it would be better to replace 40kΩ resistor with a higher resistance one. I.e. on a 5kV fence with 100kΩ resistor, this sensor would have nominal output voltage of 2.5V.


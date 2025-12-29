# Wiring and connecting ESP32-wroom-32U on protoboard
High Voltage sensor components gets wired as per previously created diagram.

Plenty of space left for other sensors and wiring to the prototype.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a209106a-1e79-4553-9aac-be9570821da3" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/d33f44b7-4e52-4fba-9072-9b72e1af48c2" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/7ff16819-cb00-4bb9-b146-3dc6b7dc4ee7" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/af21fd35-edec-41ec-af97-3675ad0ddd82" />



# Installing firmware via ESPHome
Using ESPHome Device Builder update prototype-a.yaml adc sensor and Install firmware to ESP32 device.
This particular configuration asks ESP to read value as often as possible and select highest value. Since it will miss fence pulse most of the time it tries to read value, it will get near zero voltage (it will be near but not 0V, you need to find your own floor, in my case it was ~0.14V)

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2a51c139-0e8f-4795-b90a-93434b4f2a83" />

Example ESP log:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d22798a4-1bc7-48b8-b9bb-55a2fe2b7f2a" />

Example chart of values in HA:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/bdde6946-61b0-494e-abe5-9a135a23fbd5" />


Calibrate_linear is used to transform raw values to actual usable range. 
I chose to set my normal fence Voltage (at the end of it, no grass load, ideal conditions) to 100%, voltage noise level (0.14V) to 0 %. 

Notice that my voltage at the end of fence is way lower than I anticipated. Which is not bad, but attenuation can be tweaked voltage becomes too low to measure and work with. Alternatively, low voltage side resistors can be adjusted.


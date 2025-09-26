# Wiring and connecting ESP32-wroom-32U on protoboard
High Voltage sensor components gets wired as per previously created diagram.

Plenty of space left for other sensors and wiring to the prototype.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/a209106a-1e79-4553-9aac-be9570821da3" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/d33f44b7-4e52-4fba-9072-9b72e1af48c2" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/7ff16819-cb00-4bb9-b146-3dc6b7dc4ee7" />


# Installing firmware via ESPHome
Using ESPHome Device Builder update prototype-a.yaml adc sensor and Install firmware to ESP32 device.
<img width="450" alt="image" src="https://github.com/user-attachments/assets/d9a63e3b-c176-41d0-ae41-0f9223a03eb6" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f9888b49-bbcd-462b-8e0d-a51678be95b9" />



# Setting up Home Assistant sensor and alerts automation
Create new Automation for ESP Input Voltage entity looking for state changes depending on the requirements. 

For fence performance it is better to only alert if Voltage drops below set threshold (i.e. 7kV) for at least a minute. 

For grounding events, each data point of significantly lower Voltage (i.e. <5kV), can be reported either as an alert or as a binary value in a separate chart.

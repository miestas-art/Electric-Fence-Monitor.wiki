Initial test setup will use AA battery (1.5V) for the input.


Add sensor to Prototype-A.yaml:

>   - platform: adc
>     pin: GPIO34
>     name: "ESP Input Voltage"
>     unit_of_measurement: "V"
>     icon: "mdi:lightning-bolt"
>     attenuation: 11db
>     update_interval: 5s  # Reads the sensor every 5 seconds



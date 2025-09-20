# Install HAOS Test environment
* Install VirtualBox on local PC or computer/server on local network where Prototype device will be connected to
* Download VDI image from Home Assistant website and follow several step instructions how to launch it on VirtualBox (i.e. https://www.home-assistant.io/installation/windows)
<img width="800" alt="TEST environment of HAOS on a VirtualBox" src="https://github.com/user-attachments/assets/c30e2b74-91e8-4308-b98b-d07a493bf41c" />


# Install the ESPHome Add-on

* Install the ESPHome add-on from the Add-on Store (Settings->Add-ons->Add-on store->search for "ESPHome Device Builder"->Select&Install
* Setup start on boot for add-on and start it.
<img width="500" alt="Pigeon got a lesson!" src="https://github.com/user-attachments/assets/99a826e1-188d-4009-bc07-92047abfbc87" />


# Setup new device Prototype A

* In the ES PHome dashboard, click +NEW DEVICE
* ESPHome asks for local WiFi credentials, name for device, creates basic configuration and loads to device. Once complete, device can be connected via WiFi. Further updates are done over the air (OTA). 
* Configure basic built-in sensors (WiFi strenght, internal temperature):
<img width="500" alt="prototype-a.yaml" src="https://github.com/user-attachments/assets/5631d059-023a-4d52-a898-7e3a4173bc74" />``
<img width="250" alt="sensors reported in HAOS" src="https://github.com/user-attachments/assets/69781125-8f2a-4fcb-b01c-57c45b30feed" />




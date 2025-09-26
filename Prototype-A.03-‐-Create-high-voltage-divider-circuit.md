# Diagram of sensor
<img width="800" alt="image" src="https://github.com/user-attachments/assets/6080f0c7-0b8c-426e-a261-ab212af650cd" />


* The TVS diode direction is important - the striped side (cathode) should be connected to the ESP32 ADC pin, and the non-striped side (anode) should be connected to ground. This orientation ensures it will "clamp" any positive voltage spikes above 3.3V, safely diverting them to the ground and protecting ESP32.

* Placing the 1µF capacitor in parallel with the 40kΩ resistor chain will smooth out the voltage peaks and provide a more stable reading for the ESP32.

* High voltage wire must be at least 2cm away from any sensor components, metal parts (except 200MΩ resistor to which it connects). 

* Given fence voltage of 14.5 kV expected voltage on ADC pin is 2.9V (in perfect conditions)
<img width="500" alt="output voltage calculation" src="https://github.com/user-attachments/assets/0ea9e699-ad8e-427c-a5a2-9ed2edd5406f" />

* To get better resolution for lower voltage fences, it would be better to replace 40kΩ resistor with a higher resistance one. I.e. on a 5kV fence with 100kΩ resistor, this sensor would have nominal output voltage of 2.5V.

* This sensor should not be used for fences of more than 15kV unless resistors are adjusted accordingly.

# Sensor voltage output depending on fence voltage



<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/miest/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/miest/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:1.0pt solid #CCCCCC;
	white-space:normal;}
.xl64
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	vertical-align:middle;
	border:1.0pt solid #CCCCCC;}
.xl65
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:"0\.0";
	text-align:right;
	border:1.0pt solid #CCCCCC;
	white-space:normal;}
.xl66
	{font-size:10.0pt;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:"0\.0";
	border:1.0pt solid #CCCCCC;
	white-space:normal;}
-->
</head>

<body link="#0563C1" vlink="#954F72">


Fence   Voltage (kV) | Sensor Output Voltage (V)
-- | --
1,0 | 0,2
2,0 | 0,4
3,0 | 0,6
4,0 | 0,8
5,0 | 1,0
6,0 | 1,2
7,0 | 1,4
8,0 | 1,6
9,0 | 1,8
10,0 | 2,0
11,0 | 2,2
12,0 | 2,4
13,0 | 2,6
14,0 | 2,8



</body>

</html>

# Capacitor selection
Our Energizer is producing pulses every 1000-1100ms.
ESP32 will measure voltage every 5ms and select highest value in the 240 samples (1200ms) to report to the HA system once per 1.2s.
* Smaller than 1uF capacitor is going to produce very inconsistent results, or sampling interval will need to be much higher (shorter than 5ms)
* 1uF capacitor will discharge from 2.9V to 2.56V in 5ms, chance of capturing >88% of peak Voltage value within 1200ms will be 100%
* 10uF capacitor will discharge from 2.9V to 2.56V in 49.9ms, chance of capturing >98% of peak Voltage value within 1200ms will be 100%
* Higher than 10uF capacitor is posing risk of residual voltage build-up

Hence it is best to use capacitor of 1-10uF. 

It is sufficient to detect >88% of fence voltage, especially if it's measured over longer periods of time (minutes, hours), but it will work even for single pulse grounding event detection (note - due to imprecise pulse period of electric fence, it's possible to capture 2 pulses within 1200ms and if one of them is actual grounding event - it will be lost).  
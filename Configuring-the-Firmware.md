# The Firmware Configuration

The firmware is extremely configurable, which provides a high flexibility. The drawback is the high number of configuration options that have to be understood to fully use the the H32. The options fall into different categories which are quite distinct, and we'll examine every one of them.

One important point regards output pins. These can be wired in different ways e.g., an LED might be turned on by switching the pin to GND (active low) or by switching it to Vcc (active high). To allow you to configure this with a minimal overhead, pin numbers that are positive are assumed to be active high, and pin numbers that are negative are considered active low. An example: We have an LED on pin 2 that turns on if the pin goes to Vcc. Then we use the pin number 2 in the configuration. If we have an LED on the same pin the turns on if the pin goes to GND, then we use the pin number -2 in the configuration.

# Basic Configuration

This block of options contains the basic configuration.

|Option|Description|
|---|---|
|Device Name|The name of the device is used for the captive portal, as the WiFi device name and for the OTA identification. The default is the prefix "H32-" followed by a unique identifier for each ESP32 (part of the MAC address).|
|LED Pin| This pin is used for the LED signaling the current state. Can be turned off with the value 0.|
|Additional Trigger Pin|If this pin is set and not 0, it is used as an additional trigger pin to enter the portal mode. You can connect a button to GND or simply connect the pin to GND using a cable.|
|WeFi Connection Timeout| The WiFi connection timeout determines how long the H32_Basic tries to connect to the network before giving up. If the connection attempt was unsuccessful, dynamic backoff will be used to determine the sleep time.|

Here is a screenshot of my test configuration:<br/>
<img src="miscellaneous/page_config_basic.png" width=50%>

# RTC Configuration

|Option|Description|
|---|---|
|||

Here is a screenshot:<br/>
<img src="miscellaneous/page_config_rtc.png" width=50%>

Configuration of the Voltage Measurements

|Option|Description|
|---|---|
|||

Here is a screenshot:<br/>
<img src="miscellaneous/page_config_measurements.png" width=50%>

# Service Configuration

|Option|Description|
|---|---|
|||

Here is a screenshot:<br/>
<img src="miscellaneous/page_config_services.png" width=50%>

# MQTT Configuration

|Option|Description|
|---|---|
|||

Here is a screenshot:<br/>
<img src="miscellaneous/page_config_mqtt.png" width=50%>

# NTP Configuration

|Option|Description|
|---|---|
|||

Here is a screenshot:<br/>
<img src="miscellaneous/page_config_ntp.png" width=50%>

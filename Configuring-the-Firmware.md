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

Here is a screenshot of my configuration:<br/>
<img src="miscellaneous/page_config_basic.png" width=50%>

# RTC Configuration

Here we configure the RTC-controlled sleep time (in which the H32 is in low power mode), the dynamic backoff factor and the backoff limit.

Whenever the H32 gets a connection to the WiFi network and transmits its data, it afterwards sleeps for "sleep time" seconds. In the configuration shown in the screen shot this is 60s.

If the connection to WiFi was unsuccessful, then the sleep time is multiplied by the RTC backoff factor. In the configuration shown below this value is 1.5,so, if this happens the first time, then new sleep time is 90s. If after the 90s the connection was successful we are back at 60s. But if we again have problems connecting to the network, the 90s will again be multiplied by the backoff factor, leading to a sleep time of 135s, and an overall backoff factor of 2.25 (1.5 * 1.5). After the 135s, the next connection attempt is started. If successful, we are again back at 60s. But if we are unsuccessful for the third time, we multiply again, and we are now at a backoff factor of (1.5 * 1.5 * 1.5) or 3.375. Thus the effective sleep time will be 202.5s. This goes on until the overall backoff factor exceeds the RTC Backoff Limit, which in our screenshot is 4.00. So, if we are unsuccessful for a fourth time, the backoff factor would be (1.5 * 1.5 * 1.5 * 1.5) or 5.0625. This will be capped to the limit, so the resulting factor will be 4.0 (leading to 240s sleep time) for all the remaining unsuccessful attempts.

This allows us to very finely adjust the backoff algorithm to our needs and to the situation of the H32.

|Option|Description|
|---|---|
|RTC Sleep Time in seconds|Basic sleep time that is used whenever the last WiFi connection attempt was successful|
|RTC Backoff Factor|The backoff factor is used to determine the multiplier for the sleep time in case of unsuccessful attempts (factor^unsuccessful attempts)|
|RTC Backoff Limit|The limit is used as the maximum backoff factor that caps the calculated backoff factor after a larger number of unsuccessful events|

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

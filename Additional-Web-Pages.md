The portal allows to configure all the parameters using the URL "/params". At the top of this page two additional web pages are linked, an I2C scan page, and a page that shows the current measurements, which additionally allows to set the RTC to the NTP time.

<img src="miscellaneous/page_tools.png" width=30%>

# The I2C Scanner

This page is reachable from the Firmware configuration page, or directly using the URL "/i2c_scan". Every time you call it, a new scan is initiated. The H32 without additional I2C devices should show the following:

<img src="miscellaneous/page_i2c_scan.png" width=30%>

The device on I2C address 0x39 is the RTC, and the device on I2C address 0x59 is the AHT10 sensor.

# Measurements

This page is reachable from the Firmware configuration page, or directly using the URL "/i2c_scan". Every time you call it, a new scan is initiated. The H32 without additional I2C devices should show the following:


<img src="miscellaneous/page_devices.png" width=30%>

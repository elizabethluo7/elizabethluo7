# Monitoring sourdough fermentation

**Embedded systems · Bare-metal C, ATmega328PB and ESP32-CAM**

I built a monitor that estimates fermentation progress from the changing height of a sourdough starter. A time-of-flight sensor measures the distance to the surface. As the starter rises, that distance falls.

I wrote bare-metal C firmware to filter the measurements and classify five fermentation stages. A thermistor provided feedback for PID heating control. The system also included a display connected over SPI, feeding alerts and Wi-Fi image capture.

In bench tests, the monitor detected height changes as small as **2 mm**. That measurement describes the height sensor’s performance. Assessing the accuracy of stage predictions across different starters would require a separate test.

[Back to portfolio](https://github.com/elizabethluo7)

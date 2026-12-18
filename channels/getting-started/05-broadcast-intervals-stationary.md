# Stationary Nodes
## Device (Settings > Device)
* **Node Info Broadcast Seconds:** **`43200` (12 hours)** *(0 is default of 3 hours)*
* **Hop Count:** **Set as high as is needed.** If this node won't be sending any messages that need to be heard far away (such as a rooftop relay where all the messages come from other nodes nearby), hop count doesn't matter. The hop count for a message is set by the sending node, so if your pocket node is set to 7 and roof node to 3, the message sent from the pocket node will travel 7 hops. If you are sending from a stationary node, set it to 5-7 or as high as needed.
## Position (Settings > Position)
* **Smart Broadcast:** **OFF** *(default is ON)*
### If GPS is Enabled
* **Position Broadcast Interval:** **`43200` (12 hours)** *(0 is default of 900 seconds / 15 minutes)*
* **GPS Update Interval:** **`21600` (6 hours)** *(0 is default of 120 seconds / 2 minutes)*
## Telemetry (Settings > Module Configuration > Telemetry) *(If enabled)*
* **Broadcast Device Metrics:** **`3600` (1 hour)** *(0 is default of 1800 seconds / 30 minutes)*
* **Device Metrics Update Interval:** **`3600` (1 hour)** *(0 is default of 1800 seconds / 30 minutes)*
* **Environment Metrics Update Interval:** **`3600` (1 hour)** *(0 is default of 1800 seconds / 30 minutes)*
* **Power Metrics Update Interval:** **`3600` (1 hour)** *(0 is default of 1800 seconds / 30 minutes)*
## MQTT (Settings > Module Configuration > MQTT)
* **Map Report Publish Interval:** **`21600` (6 hours)** *(0 is default of 3600 seconds / 1 hour)*
## Neighbor Info (Settings > Module Configuration > Neighbor Info)
* **Neighbor Info:** **`39600` (11 hours)** *(default is 14400 seconds / 4 hours)*

#### The term _**Sensor**_ means to "go out and get information, or a conduit through which information is received".   

_**Sensors**_ in HTM.java are "Network reception or retrieval objects". They come in 4 flavors; only 3 of which are of any concern to a user, the fourth (HTMSensor) is a wrapper around the other three - which is HTM Network aware. These are:
* **[FileSensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/FileSensorTest.java)** - Attaches to a file source specified by a path, and reads in CSV data, line by line.
* **[URISensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/URISensorTest.java)** - Connects to a URL, and reads in CSV data line by line.
* **[ObservableSensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/ObservableSensorTest.java)** - Created by passing in a _**[Publisher](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/ObservableSensorTest.java#L102)**_ which can be programmatically fed CSV data, line by line.

Sensors are general data retrieval mechanisms
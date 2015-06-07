The term _**Sensor**_ means to "go out and get information, or a conduit through which information is received". _**Sensors**_ in HTM.java are "Network reception or retrieval objects". They come in 4 flavors; only 3 of which are of any concern to a user, the fourth (HTMSensor) is a wrapper around the other three - which is Network aware. These are:
* **FileSensor** - Attaches to a file source specified by a path, and reads in CSV data, line by line.
* **URLSensor** - Connects to a URL, and reads in CSV data line by line.
* **ObservableSensor** - Created by passing in a _**Publisher**_ which can be programmatically fed CSV data, line by line.


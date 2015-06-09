#### The term _**Sensor**_ means to "go out and get information, or a conduit through which information is received".   

_**Sensors**_ in HTM.java are "Network reception or retrieval objects". They come in 4 flavors; only 3 of which are of any concern to a user, the fourth (HTMSensor) is a wrapper around the other three - which is HTM Network aware. These are:
* **[FileSensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/FileSensorTest.java)** - Attaches to a file source specified by a path, and reads in CSV data, line by line.
* **[URISensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/URISensorTest.java)** - Connects to a URL, and reads in CSV data line by line.
* **[ObservableSensor](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/ObservableSensorTest.java)** - Created by passing in a _**[Publisher](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/ObservableSensorTest.java#L102)**_ which can be programmatically fed CSV data, line by line.

Sensors are general data retrieval mechanisms and could potentially be used outside of the NAPI framework. A Decorator-Pattern is used with them to wrap them in an _**HTMSensor**_ which grants it HTM Network awareness and transforms the Stream into an HTM specific source of data (i.e. The _**Header**_ retrievable from the HTMSensor must be 3 lines long to support HTM Network specific headers).

***
#### Sensor Creation
Here is an example of _**Sensor**_ creation for all 3 types:
``` Java

// ---  File
Sensor.create(FileSensor::create, SensorParams.create(
                Keys::path, "", ResourceLocator.path("rec-center-hourly.csv")))

// --- URL
Sensor.create(URISensor::create, SensorParams.create(
                Keys::uri, "", "http://www.metaware.us/nupic/rec-center-hourly.csv"))

// --- Manual / Programmatic
Publisher manual = Publisher.builder()
    .addHeader("timestamp,consumption")
    .addHeader("datetime,float")
    .addHeader("T,B") //see SensorFlags.java for more info
    .build();

Sensor.create(ObservableSensor::create, SensorParams.create(
                Keys::obs, "", manual))

// From there, for "manual" input call something like: 
// (When the Sensor has been added to a Network, of course)

manual.onNext("7/2/10 0:00,21.2");
manual.onNext("7/2/10 1:00,34.0");
manual.onNext("7/2/10 2:00,40.4");
manual.onNext("7/2/10 3:00,123.4");

```
**For more info on programmatic manual entry see** [ObservableTest](https://github.com/numenta/htm.java/blob/master/src/test/java/org/numenta/nupic/network/sensor/ObservableSensorTest.java#L101)

***
#### The underlying JDK 8 Stream...
Here we will go into more of the gritty details underlying the _**Sensor**_ architecture.

Ok so what kind of magic incantation is this!?!?
``` Java
Sensor.create(URISensor::create, SensorParams.create(
                Keys::uri, "", "http://www.metaware.us/nupic/rec-center-hourly.csv"))
```

It's not so bad, trust me... :-)  

The create() method of Sensor, has the following signature:
``` Java
Sensor<URI> sensor = Sensor.create(SensorFactory factory, SensorParams params);
```

The first parameter (SensorFactory) is a [Functional Interface](http://www.lambdafaq.org/what-is-a-functional-interface/) (Meaning that it is an interface with exactly one abstract method) Inside of which (inside Sensor.create()), factory.create(params); is called. This means we can "substitute" a specific type (URISensor) which has the create(params) method and returns a specific type. This results in the factory method of URISensor (URISensor.create()) being called which returns a Sensor of type Sensor<URI>.

This magical incantation allows us to keep the Sensor creation code very concise while still allowing minimal code to create and return specific types of Sensors!

``` Java
Sensor.create( f, p -> { f.create(p); } );
```




By using a [Functional Interface](http://www.lambdafaq.org/what-is-a-functional-interface/)
_**Sensor::create**_ is a [Method Reference](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html) which points to the _**Sensor.create()**_ method which takes a _**SensorFactory**_ and a _**SensorParams**_ as parameter arguments.
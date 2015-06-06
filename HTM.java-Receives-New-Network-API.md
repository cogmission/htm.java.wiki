We're [ insert understatement here ] "_**excited**_?" to announce the completion of the Network API **(NAPI)** for the [Java™](http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html) port of NuPIC. This addition to HTM.java will usher in a whole new realm of possibilities for application integration and for streaming data applications.

Stream of consciousness you say? Maybe someday... :-) For now let us be content with easy integration of Numenta's learning, prediction, and anomaly detection algorithms into new forward-thinking Java applications; distributed data applications; and enterprise ecosystems.

Until now, Java users of NuPIC had to be content with piecing together individual algorithmic components by supplying their own duct-tape, stitching and glue. This is no longer necessary, as the NAPI is very robust; has lots of features, and most importantly - is **hypnotizing-ly easy to work with!**

Here's an example of the code it takes to get a full featured network up and running:

``` Java
Parameters p = NetworkDemoHarness.getParameters();
p = p.union(NetworkDemoHarness.getNetworkDemoTestEncoderParams());

Network network = Network.create("Network API Demo", p)
    .add(Network.createRegion("Region 1")
        .add(Network.createLayer("Layer 2/3", p)
            .alterParameter(KEY.AUTO_CLASSIFY, Boolean.TRUE)
            .add(Anomaly.create())
            .add(new TemporalMemory())
            .add(new SpatialPooler())
            .add(Sensor.create(FileSensor::create, SensorParams.create(
                Keys::path, "", ResourceLocator.path("rec-center-hourly.csv"))))));

network.start();
```

**...and that's it!**  The above network (while simple), contains a full complement of all NuPIC algorithms and computational devices. Let's list them to get an understanding of what the api is doing underneath - (from bottom to top):  

1. **ResourceLocator** - Used to locate resources on the classpath such as files or even files in Jars! It provides a virtual resource link to the Sensor. This is very useful, but does have room for improvement/enhancement (**hint**) :-)

2. **Sensor** - Contains 3 flavors: _**FileSensor**_, _**URLSensor**_, _**ObservableSensor**_. These specify different ways to connect to data and submit input into a network.

3. **MultiEncoder** - Created automatically by all _**Sensors**_ using the encoder parameters inserted into the _**Parameters**_ object and header lines found in the given file (or in the case of _**ObservableSensor**_ which is used for manual/programmatic data submission, headers can be inserted by hand). A _**MultiEncoder**_ is a specialized encoder which is a container for other encoders. In this case, there are two child encoders created; a _**Scalar**_ encoder for the "consumption" field (double); and a _**DateEncoder**_ to parse and encode the date column of the CSV input file.
 
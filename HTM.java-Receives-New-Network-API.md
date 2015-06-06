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
**...and that's it!**  

For less "ear-chattering" and more "quick-starting", see the [Quick Start Guide & Docs](https://github.com/numenta/htm.java/wiki/NAPI-Quick-Start-Guide)

Decided to stick around eh? 
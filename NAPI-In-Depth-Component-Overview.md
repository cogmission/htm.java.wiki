**[Hint:]** Drill down into each topic (by clicking the header) for more info.

**NOTE:** Not yet fully complete - **all items will have links to more in-depth detail soon**  - stay tuned!

![](http://metaware.us/nupic/layers00.gif)

#### This is a brief summary of components within a network together with a brief discussion of their usage. Let's list them to get an understanding of what the api is doing underneath - (from bottom to top): 

***
### Intra - Network

*** 
![](http://metaware.us/nupic/RegionArchitecture.png)
* **[Network](https://github.com/numenta/htm.java/wiki/The-Network)** - Contains all constructs and is the "typical" interface through which a network is used. 
Networks can contain multiple Regions which in turn (as stated above), can contain multiple Layers.

*** 
* **Region** - Also created by a factory method of _**Network**_, and is the container of _**Layers**_. 

*** 
* **Layer** - Created by a factory method of _**Network**_, this is a network specific construct which is the container for all algorithms. Layers **are** the structure or allegory for the physical layers found in the neocortex. Layers contain the columns and cells discretely used by its configured algorithms (meaning two layers must be specifically configured to share columns, cells or _**Connections**_ objects - which is possible). Multiple _**Layers**_ may be connected together within a given _**Region**_.

***
### Intra - Layer

***  
* **Anomaly** - The anomaly computer. Can be used as shown above or can be further customized by creation outside of the fluent network declaration.

*** 
* **CLAClassifier** - (Not seen below) ...at least not explicitly. 
``` Java
Network network = Network.create("Network API Demo", p)
    .add(Network.createRegion("Region 1")
        .add(Network.createLayer("Layer 2/3", p)
          **.alterParameter(KEY.AUTO_CLASSIFY, Boolean.TRUE)**
            .add(new SpatialPooler())
```

There are two things of note here. The first is that only a Boolean is declared here to indicate that a classifier is desired at this location; and secondly there is this method:  
 
``` Java 
alterParameter(KEY.AUTO_CLASSIFY, Boolean.TRUE) 
``` 
_This method statement which is specifically injected here, tells the framework to use a **copy** of the **Parameters** object within this **Layer**. Normally, **Parameters** are inherited from the parent container (i.e. **Region** or **Network**), but when used, this method allows local altering of a given parameter without affecting the **Parameters** object used throughout the network._

*** 
* **TemporalMemory** - Optionally added to a given network's _**Layer**_ to provide temporal/sequence learning. The TemporalMemory is automatically configured during Layer initialization using the specified _**Parameters**_ object.

***  
* **SpatialPooler** - Optionally added to a given network's _**Layer**_ to provide spatial learning. The SpatialPooler is automatically configured during Layer initialization using the specified _**Parameters**_ object.


***
### Intra - Sensor

*** 
* **[Sensor](https://github.com/numenta/htm.java/wiki/Sensors)** - Contains 3 flavors: _**FileSensor**_, _**URLSensor**_, _**ObservableSensor**_. These specify different ways to connect to data and submit input into a network.

*** 
* **[MultiEncoder](https://github.com/numenta/htm.java/wiki/MultiEncoders)** - Is created _automagically_ by all _**Sensors**_ using the encoder parameters inserted into the _**Parameters**_ object and header lines found in the given file (or in the case of _**ObservableSensor**_ which is used for manual/programmatic data submission, headers can be inserted by hand). A _**MultiEncoder**_ is a specialized encoder which is a container for other encoders. In this case, there are two child encoders created; a _**Scalar**_ encoder for the "consumption" field (double); and a _**DateEncoder**_ to parse and encode the date column of the CSV input file.

*** 
* **ResourceLocator** - Used to locate resources on the classpath such as files or even files in Jars! It provides a virtual resource link to the Sensor. This is very useful, but does have room for improvement/enhancement (**hint**) :-)

*** 
* [**Input File Format**](https://github.com/numenta/nupic/wiki/NuPIC-Input-Data-File-Format) - Here is an example input file header: (All headers must have 3 lines - column names; data types; and control flags)  

> timestamp,consumption,type  
datetime,float,list  
T,,C   

HTM.java follows the NuPIC Input File Format seen at the link above - _**except**_ - for a couple of flags (see [HTM.java SensorFlags](http://www.metaware.us/nupic/java/doc/org/numenta/nupic/network/sensor/SensorFlags.html)). These are the "L" flag which specifies a "learning" column, and the "B" flag which is automatically inserted into the file when no flag is specified for a column (which you don't have to be concerned with really). The "T" flag while encouraged, does not mean that the encoders cycle through known datetime formats.  

For the time being, date formats are specified in the _**Parameters**_ object like this:
``` Java
Parameters p = ...
p.put(KEY.DATEFIELD_PATTERN.getFieldName(), "MM/dd/YY HH:mm");
```
Where all Date formats follow the normal Java conventions seen here: [from Joda Time Library](http://joda-time.sourceforge.net/apidocs/org/joda/time/format/DateTimeFormat.html) 

For example formats, see the [DateEncoder](https://github.com/cogmission/htm.java/blob/netprep/src/main/java/org/numenta/nupic/encoders/DateEncoder.java#L117) class

*** 
* [**Parameters**](https://github.com/numenta/htm.java/wiki/Parameters) - Settings containers used as arguments to the _**Network.create()**_ methods. The "harness" classes help to keep the code concise by offloading parameter configuration to another general class. These may or may not be configured to your liking, and are used for demonstration purposes here.

Example used in the [Quick Start Guide](https://github.com/numenta/htm.java/wiki/NAPI-Quick-Start-Guide) 
``` Java
Parameters p = NetworkDemoHarness.getParameters();
p = p.union(NetworkDemoHarness.getNetworkDemoTestEncoderParams());
```

**Next:** [Roadmap](https://github.com/numenta/htm.java/wiki/Roadmap)
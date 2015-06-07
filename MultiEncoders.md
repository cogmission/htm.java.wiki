#### MultiEncoders are "compound" encoders (containers for sub-encoders or child encoders).

MultiEncoders can be added to a Network in two ways:
* The most common is to let it be created by adding a _**Sensor**_ to a network (which automatically adds a _**MultiEncoder**_ as a byproduct). The _**Parameters**_ configuration is described in detail on the **[Parameters](https://github.com/numenta/htm.java/wiki/Parameters#configuring-encoder-parameters)** wiki page. _**Sensor**_ configuration is [described separately on their own page](https://github.com/numenta/htm.java/wiki/Sensors)

* The second way is to simply add a _**MultiEncoder**_ to a _**Layer**_. This method is used when you want to automatically configure a MultiEncoder without creating a _**Sensor**_.

Here is an example:
``` Java
Parameters p = NetworkTestHarness.getParameters();
p = p.union(NetworkTestHarness.getDayDemoTestEncoderParams());
p.setParameterByKey(KEY.RANDOM, new MersenneTwister(42));
        
Network n = Network.create("test network", p)
    .add(Network.createRegion("r1")
        .add(Network.createLayer("4", p)
            .add(MultiEncoder.builder().name("").build())));
```

In the example above, the specified _**MultiEncoder**_ will be automatically configured (have the appropriate child encoders [inferred by the _**Parameters**_] inserted and configured) such that subsequent input into the network will be appropriately encoded!
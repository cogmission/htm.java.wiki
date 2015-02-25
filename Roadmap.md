## On the road again...

**Thanks to a lot of work by the community, HTM.java has now arrived at a milestone in its usability!**

We are now going to take a look at its overall ease of use. In order to address this we are going to take a look at the Network aspect of NuPIC's component stack. As a result, the road to the future of HTM.java will contain the following:    

1. **~~Anomaly Detection Module~~** - _Added in because the Python version of the Network API Demos use anomaly prediction, so because the demos are the Network API deliverables and sanity check - we had to do this first!_ [**Done!**](https://github.com/numenta/htm.java/wiki/Anomaly-Detection-Module) **Quick preview of code** [here](https://github.com/numenta/htm.java/tree/master/src/main/java/org/numenta/nupic/algorithms)   

2. **Network Architecture** - As with the Python version of NuPIC, HTM.java needs container constructs to easily assemble layers of components together, as well as insert combinations of components into a single layer. The network idea takes assemblies of core components and chains them together in much the same way as layers are interconnected in the neocortex. This "layering" enables the robustness of predictive outcomes inherent with HTM's. [**_NEW Requirements Doc!_**](https://github.com/numenta/htm.java/wiki/Network-API-Requirements-&-Architecture)

>    **Note:** For an example of a quick & dirty way to tie components together in an _ersatz_ network: see [this](https://github.com/numenta/htm.java/tree/master/src/main/java/org/numenta/nupic/examples)

3. **Swarming** - We also need to add the Particle Swarm algorithms which are used to converge on the optimal configuration setup for a given Network architecture's model(s). The current home for the code that will be ported can be found [here](https://github.com/numenta/nupic/tree/master/nupic/swarming) but will be separated out to be used as a standalone algorithmic library.

**...so to summarize, right now what's being worked on is a [Network Architecture](https://github.com/numenta/nupic/wiki/NuPIC-Architecture#31-network-structure).** So for the next few weeks, if you need to figure out how to utilize the current components of HTM.java, take a look at how the pieces are assembled in the Python version described by the link in the first part of this sentence.  **(Don't worry, the Network on it's way!)**

<br><br>
## Of course we still need demos!

**The easiest way to contribute! Here are some of the demos for individual components**

* SpatialPooler examples: **completed!**  [found here](https://github.com/numenta/htm.java/tree/master/src/main/java/org/numenta/nupic/examples/sp)
* TemporalPooler examples: [found here](https://github.com/numenta/nupic/tree/master/examples/tp)
* ~~There are still a few encoders that need to be ported. [See the list here.](https://github.com/numenta/htm.java/issues)~~ **Now Complete!** See full list [here](https://github.com/numenta/htm.java/tree/master/src/main/java/org/numenta/nupic/encoders)

**For up-to-the-minute tracking of updates, follow:** [#HtmJavaDevUpdates](https://twitter.com/hashtag/HtmJavaDevUpdates?src=hash)

**Next:** [Browse Java Docs](http://numenta.org/docs/htm.java)
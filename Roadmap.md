## On the road again...

## This Page Will Be Updated Today! Exciting Release On The Way!

At this point the SpatialPooler can be connected to the TemporalMemory to produce output
within a given Java project - since those two classes represent the major inference functionality of NuPIC. However, in order to exactly reproduce the convenience of the [Online Prediction Framework](https://github.com/numenta/nupic/wiki/Online-Prediction-Framework), other structures would be needed - and so those are next on the list to be implemented. 

The anticipated roadmap is as follows:

1.) Create the BaseEncoder and derivative encoders which are currently relevant (since one or two may have become obsolete). The culmination of which should be the GEOSpatialEncoder. For more discussions of these [see here](https://github.com/numenta/nupic/wiki/Encoders)

**UPDATE !!: 6 encoders are now completed: _ScalarEncoder_, _CategoryEncoder_, _CoordinateEncoder_, _GeospatialCoordinateEncoder_, _PassThruEncoder_, and _SparsePassThruEncoder_!**

**NEW UPDATE !!: now _LogEncoder_ and _MultiEncoder_ too!**

### Call to Arms: [HTM.java needs you!](http://lists.numenta.org/pipermail/nupic-hackers_lists.numenta.org/2014-November/002819.html)

2.) Classifiers will then be next on the list which will complete the current hierarchy of functionality. _**Now Started!!**_

3.) Following this, Layer and Regional constructs will be created to coordinate and manage data flow in a given hierarchy.

4.) Then we'll loop around and take a look at what "Research" sensorimotor based new development can be formally pulled in and guide the reshaping of the Java version to a form that reflects the most current theory. For more on the new development see [here](https://github.com/numenta/nupic/wiki/Sensorimotor-Integration)

5.) Swarming. This may be out of order (to be determined later)

6.) Then we'll do an optimization/performance pass over the entire codebase to make it at least as fast as whatever C++ version is available.  (*wink*)

7.) Demos (**Could use immediate collaborative contribution here**; right now to implement the Python examples of direct component usage such as direct SpatialPooler usage examples or TemporalMemory direct usage examples!!)  This would be very useful!

* SpatialPooler examples: [found here](https://github.com/numenta/nupic/tree/master/examples/sp)
* TemporalPooler examples: [found here](https://github.com/numenta/nupic/tree/master/examples/tp)

**For up-to-the-minute tracking of updates, follow:** [#HtmJavaDevUpdates](https://twitter.com/hashtag/HtmJavaDevUpdates?src=hash)

**Next:** [Browse Java Docs](http://numenta.org/docs/htm.java)
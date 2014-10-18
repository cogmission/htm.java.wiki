## On the road again...

At this point the SpatialPooler can be connected to the TemporalMemory to produce output
within a given Java project - since those two classes represent the major inference functionality of NuPIC. However, in order to exactly reproduce the convenience of the [Online Prediction Framework](https://github.com/numenta/nupic/wiki/Online-Prediction-Framework), other structures would needed - and so those are next on the list to be implemented. 

The anticipated roadmap is as follows:

1.) Create the BaseEncoder and derivative encoders which are currently relevant (since one or two may have become obsolete). The culmination of which should be the GEOSpatialEncoder. For more discussions of these [see here](https://github.com/numenta/nupic/wiki/Encoders)

2.) Classifiers will then be next on the list which will complete the current hierarchy of functionality.

3.) Following this, Layer and Regional constructs will be created to coordinate and manage data flow in a given hierarchy.

4.) Then we'll loop around and take a look at what "Research" sensorymotor based new development can be formally pulled in and guide the reshaping of the Java version to a form that reflects the most current theory. For more on the new development see [here](https://github.com/numenta/nupic/wiki/Sensorimotor-Integration)

5.) Then we'll do an optimization/performance pass over the entire codebase to make it at least as fast as whatever C++ version is available.  (*wink*)
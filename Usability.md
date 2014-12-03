## This Page Will Be Updated Today! Exciting Release On The Way!

As of today, a great amount of functionality can be derived from the use of the current code. Today the code consists of a complete [SpatialPooler](http://www.cognitionmission.com/nupic/java/doc/org/numenta/nupic/research/SpatialPooler.html) and [TemporalMemory](http://www.cognitionmission.com/nupic/java/doc/org/numenta/nupic/research/TemporalMemory.html), which is all that's required in order to do basic inferencing.

However, the SpatialPooler (the _basic component_ entry point into the CLA model) requires _Sparse Data Representations_(SDR's). Here is some information regarding this topic:<BR>
* [Sparse Distributed Representations](https://github.com/numenta/nupic/wiki/Sparse-Distributed-Representations)<BR>
* Sparse Distributed Representations - Encoder [(Video discussion) ](https://www.youtube.com/watch?v=_q5W2Ov6C9E)<BR>

We say "basic component", because typically the entry point would be a containing entity called a Region.

In order to produce SDR's, an Encoder is required. There are several Python encoders; some for general use and some for more specialized use cases. If you are anxious to get started using the Java version of the CLA algorithms, then at least a rudimentary implementation of these would be required. **(Fear not! The Java version of this functionality is being developed as we speak!)** This information is merely provided for those who absolutely cannot wait :-)


**UPDATE !!: 6 encoders are now completed: _ScalarEncoder_, _CategoryEncoder_, _CoordinateEncoder_, _GeospatialCoordinateEncoder_, _PassThruEncoder_, and _SparsePassThruEncoder_!**

**NEW UPDATE !!: now _LogEncoder_ too and _MultiEncoder_ too!**

The output of the SpatialPooler is fed into the TemporalPooler which then outputs SDR's representing predicted input of the next inferencing cycle. In order to relate this "prediction" to a result in the context of the input, in some cases a Classifier is used. 

While it is true that some missing components will limit the usability of this code in its present stage of development, there is still some basic utility which can be derived; and rest assured, more is on its way in the upcoming weeks!

For more information about upcoming development, see: [the Roadmap](https://github.com/numenta/htm.java/wiki/Roadmap)

**Next:**  [Architecture](https://github.com/numenta/htm.java/wiki/Architecture)
## Anomaly Detection / Anomaly Likelihood Functionality Added!

As part of the Network API development effort, it was decided that the production of a [Java™](http://www.oracle.com/technetwork/java/javase/overview/java8-2100321.html) version of the Python [ NuPIC Network API Demo(s) ](https://github.com/numenta/nupic/tree/master/examples/network)***(PNA)*** would be one of its downstream validating deliverables. One of the *PNA* Demo's dependencies was the as of yet uncompleted Anomaly/AnomalyLikelihood computation classes. As such, a giant segue (read **sidetrack** :-P) was born!

So as a result we now have a major piece of functionality added to the ["Algorithms" package](https://github.com/numenta/htm.java/tree/master/src/main/java/org/numenta/nupic/algorithms) which contains the classes organized around CLA Classification.

#### Usage

There are 3 explicit modes in which anomaly functionality can be used:

<blockquote>
<ol>
<li> **Static call to obtain anomaly score**</li>
</ol>
</blockquote>
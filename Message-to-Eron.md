@EronWright  

After thinking about things long and hard last night I believe I've arrived at the cause of our confusion.  I realized that the design was attempting to be too many things to too many people, and as a result I've decided to "re-work" the interface design and remove all knowledge of "Flink" (or any other distribution framework) from the project. Here's why...

HTM.java operates at a lower level than projects which use it in distribution/clustering frameworks. As a result, I don't think it should even "know" about how it would be used by such frameworks - and should merely be able to be included in those kind of projects, and "accommodate" their usage by offering the low-level interface necessary for integration into projects which "use" it at a higher abstraction level, such as Akka, Spark and Flink oriented projects. 

The main purpose of the **PersistenceAPI** is:

1. To be able to swap many different Networks in and out of memory (to and from disk). **This is the _main_ purpose and the most required use case.** 
2. To be able to store a Network.
3. To be able to checkpoint a Network while running.
4. **This implies:** The ability to reduce a Network to a transmittable format (binary or json).  

The adherence to the above design criteria should allow for its use by distribution frameworks as well.  

As a result, I'm going back to the drawing board to simplify the API and return it to its "core" purpose. 

@EronWright: The KryoSerializer should exist inside of the Flink-htm.java wrapper project and not in HTM.java proper. Now that we've worked out the specific serialization issues you were having, it should be clear how to interact with HTM.java to get your job done (i.e. using your knowledge of the Persistable interface to call the required pre/post serialize methods to invoke the work necessary to serialize a Network and its components such as the Inference object).  

I apologize for any confusion this has caused anyone. Due to the community nature of this project, my first instinct is to try and make everybody happy however, this isn't always possible and maybe _shouldn't be_ in order to keep design criteria crisp and clear.
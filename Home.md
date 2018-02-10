Welcome to the spark-nlp wiki!  

spark-nlp is an NLP library built purposely to leverage the existing data structures in spark and thus benefits from Spark's ability to process large distributed data.

spark-nlp enables you to deploy Natural Language Processing components in the familiar environment of `Spark ML` allowing you to take advantage of a Spark's simple and easy to use API and chaining of processing components in a `pipeline`. This means you can now seamlessly chain NLP components with the wider machine learning algorithms and featurizers available in Spark.

This wiki provides an easy to use documentation of the library, supported with examples exploring the many unique features of this library. 

```scala
import org.apache.spark.sql.functions._   
val pipeline = new Pipeline().setStages(Array(1,2,3))
```

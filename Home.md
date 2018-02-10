Welcome to the spark-nlp wiki!  

spark-nlp is an NLP library built to purposely leverage the existing data structures in spark and thus benefits from Spark's ability to process large distributed data.

spark-nlp enables you to deploy Natural Language Processing components in the familiar environment of Spark ML allowing you to take advantage of a spark's simple API and chaining of processing components in a `pipeline` 

```scala
import org.apache.spark.sql.functions._   
val pipeline = new Pipeline().setStages(Array(1,2,3))
```

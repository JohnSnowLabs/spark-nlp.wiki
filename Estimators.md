What are estimators?


### Estimator example
```scala
import org.apache.spark.ml.feature.{CountVectorizer, CountVectorizerModel}

val cvModel : CountVectorizerModel  = new CountVectorizer()
                                          .setInputCol("tokens")
                                          .setOutputCol("termfreq")
                                          .setMinDF(3)
                                          .fit()
val transformedDFCountVector = cvModel.transform(transformedDF)
```

Spark-NLP makes use of these structures and `pipelines`.  
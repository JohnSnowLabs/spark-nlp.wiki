What are transformers in Spark?

### Transformer example
```scala
//transformer directly computes result dataframe using .transform(). 
//It does NOT need an initial pass over the data [.fit()].
import org.apache.spark.ml.feature.Tokenizer

val df = spark.createDataFrame(Seq((1,"this is tokenizer test"), 
                                   (2,"this is a second document to be tokenized"))).toDF("id","text")

val tokenizer = new Tokenizer()
                    .setInputCol("text")
                    .setOutputCol("tokens")

val transformedDFTokens = tokenizer.transform(df)
```


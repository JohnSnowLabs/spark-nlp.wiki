**_status ongoing_**

# Example

```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

 val englishPhrase: String = "In the third category he included those Brothers (the majority) " +
    "who saw nothing in Freemasonry but the external forms and ceremonies, and prized the strict " +
    "performance of these forms without troubling about their purport or significance."

val df = spark.createDataFrame(Seq((1,s"$englishPhrase"))).toDF("id","text")

val documentAssembler = new DocumentAssembler()
                            .setInputCol("text")
                            .setOutputCol("document")
                            .setIdCol("id")

val doc = documentAssembler.transform(df)
```

## 1. The regex matcher
```

```
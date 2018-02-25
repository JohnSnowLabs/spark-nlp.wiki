**status: ongoing**

The Stemmer annotator generates stems from tokens. Stems are a derived root form of a word by sytematically removing/replacing the suffix of the word. The goal is to arrive at the same root form of words that mean the same thing. e.g. go, going -> go.   
SparkNLP uses the XXXXXXX stemmer




# Example
The stemmer requires tokens
```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

val df = spark.createDataFrame(Seq((1,"Help Helping Helped Helps Helper")))
              .toDF("id","text")

val documentAssembler = new DocumentAssembler()
                            .setInputCol("text")
                            .setOutputCol("document")
                            .setIdCol("id")

val doc = documentAssembler.transform(df)


val tokenizer = new Tokenizer()
                    .setInputCols("document")
                    .setOutputCol("tokens")

val tokensDF = tokenizer.transform(doc)

tokensDF.show()
//Input:  "Help Helping Helped Helps Helper"
//Expected output: ["Help", "Helping", "Helped", "Helps", "Helper"]
```

## 1. Basic Stemmer

```scala
val stemmer = new Stemmer()
                  .setInputCols("tokens")
                  .setOutputCol("stems")
                  //.setPattern("english")

val stemsDF = stemmer.transform(tokensDF)

stemsDF.show()
//Input: ["Help", "Helping", "Helped", "Helps", "Helper"]
//Expected output: ["help", "help", "help", "help", "helper"]
```
<font color="red"> Status: Ongoing </font>

The Normalizer is used to clean up tokens by removing unwanted characters and has the option to convert all tokens to lower case.
- [Requires](https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer)
- [Output](https://github.com/easimadi/spark-nlp/wiki/Normalizer#outputs)
- [Parameters](https://github.com/easimadi/spark-nlp/wiki/Normalizer#paramet-setters)  
[`setInputCol`](https://github.com/easimadi/spark-nlp/wiki/Normalizer#setinputcol) [`setOuputCol`](https://github.com/easimadi/spark-nlp/wiki/Normalizer#setinputcol) [`setPattern`](https://github.com/easimadi/spark-nlp/wiki/Normalizer#setpattern) [`setLowersase`](https://github.com/easimadi/spark-nlp/wiki/Normalizer#setlowercase)
- [Examples](https://github.com/easimadi/spark-nlp/wiki/Normalizer#examples)

<br/>

Requires  
---	
`token` annotation type

Outputs
---	
`token` annotation type

<br/>

# Parameter Setters
[setInputCol](https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer)
---	
set `token` annotation type input column name(string) to be cleaned.

[setOutputCol](https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer)
---	
`token` annotation type output column name(string) to hold the output annotation.  

[setPattern](https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer)
---	
Optional regex pattern matches that would be removed.   
Default: `'[^\pL+]'` any non-language character will be removed including numbers.

[setLowercase](https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer)	
---
Optional Boolean when set to `true` will return lowercase form of the input token.  
Default: `true`

<br/>

# Examples
The Normalizer requires Tokens

```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

val df = spark.createDataFrame(Seq((1,"token TOKEN Token token!!££12 token1234"))).toDF("id","text")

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
//Input: "token TOKEN Token token!!££12 token1234"
//Expected Output: ["token", "TOKEN", "Token", "token!!££12", "token1234"]
```

## 1. Default Normalizer  
Default behaviour removes non-language characters including numbers.
```scala
val normalizer = new Normalizer()
                      .setInputCols("tokens")
                      .setOutputCol("cleanTokens")
                      //.setPattern("[^\\pL+]")
                      //.setLowercase(true)

val cleanTokensDF = normalizer.transform(tokensDF)

cleanTokensDF.show()
//Input: ["token", "TOKEN", "Token", "token!!££12", "token1234"]
//Expected output: ["token", "token", "token", "token", "token"]
```

## 2. Normalizer with Pattern
Assuming we want to keep numbers, we can change the default pattern.
```scala
normalizer.setPattern("[^\\w+]")

val cleanTokensWithNumbersDF = normalizer.transform(tokensDF)

cleanTokensWithNumbersDF.show()
//Input: ["token", "TOKEN", "Token", "token!!££12", "token1234"]
//Expected output: ["token", "token", "token", "token12", "token1234"]
```


<font color="red"> Status: Ongoing </font>

The Normalizer is used to clean up tokens by removing unwanted characters and has the option to convert all tokens to lower case.

<table> 
<tr>
        <td> <b>Requires</b> </td> 
        <td> Token annotation type </td>
</tr>
<tr>
        <td> <b>Outputs</b> </td> 
        <td> Token annotation type </td>
</tr>
 <tr>
        <th colspan="2" align="center"> Parameter Setters</th>
 </tr>
 <tr>
        <td> <a href ="https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer">setInputCol </a> </td> 
        <td> <b>Token annotation type</b> input column name (string) to be cleaned </td>
 </tr>
 <tr>
        <td> <a href ="https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer"> setOutputCol </a> </td> 
        <td> <b>Token annotation type</b> output column name (string) to hold the output annotation </td>
 </tr>
 <tr>
        <td> <a href ="https://github.com/easimadi/spark-nlp/wiki/Normalizer/_edit#2-normalizer-with-pattern"> setPattern </a> </td> 
        <td> Optional <b>regex pattern</b> matches that would be removed. <br/> Default: '[^\pL+]' any non-language character will be removed including numbers. </td>
 </tr>
 <tr>
        <td> <a href ="https://github.com/easimadi/spark-nlp/wiki/Normalizer#1-default-normalizer"> setLowercase </a></td> 
        <td> Optional <b>Boolean</b> when set to `true` will return lowercase form of the input token.<br/>
Default: true </td>
 </tr>

</table>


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


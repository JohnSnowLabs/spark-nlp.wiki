_**status: ongoing**_

The tokenizer splits sentences or documents into its individual tokens. The spark-nlp Tokenizer includes additional capability to exclude phrases or chunks that should not be tokenized among other features discussed below.




<table> 
<tr>
        <td> <b>Requires</b> </td> 
        <td> Document type annotation </td>
</tr>
<tr>
        <td> <b>Outputs</b> </td> 
        <td> Token type annotation </td>
</tr>
 <tr>
        <th colspan="2" align="center"> Parameter Setters</th>
 </tr>
 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#1-basic-tokenizer">setInputCol </td> 
        <td> <b>Document type</b> input column to be annotated </td>
 </tr>
 <tr>
        <td> <a href="https://github.com/easimadi/spark-nlp/wiki/Tokenizer#1-basic-tokenizer">setOutputCol</a> </td> 
        <td> <b>Token Annotation type</b> output column to hold the output annotation </td>
 </tr>
 <tr>
        <td> setTargetPattern </td> 
        <td> <b>Regex pattern</b> that defines the patterns to grab from text as tokens. Defaults \\S+ - meaning anything not NOT Space. _this is counter intuitive to Spark's regexTokenizer where you essentially specify the token splitter pattern and not the token pattern_</td>
 </tr>
 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#2-Composite-Tokens">setCompositeTokens</a> </td> 
        <td> <b>array of strings</b> that shouldn't be split during tokenization. _conflicts with \\w+ targetPattern_ <br/>
         setCompositeTokens(Array("New York City", "Manchester United"))
        </td>
 </tr>
<tr>
        <td> setInfixPatterns </td> 
        <td> <b>array of regex patterns</b> that match tokens within a single target. groups identify different sub-tokens. <br/> e.g "(\\p{L}+)(n't\\b)", // Weren't -> http://rubular.com/r/coeYJFt8eM <br/>
        see example below for defaults
        </td>
 </tr>
<tr>
        <td> addInfixPattern </td> 
        <td> add <b>regex pattern</b>  to infix patterns that should match tokens within a single target. groups identify different sub-tokens. 
        </td>
 </tr>
 <tr>
        <td> setPrefixPattern </td> 
        <td> <b>regex pattern</b> to match tokens that startwith a pattern. It must begin with \\A the signify the start of the match and must contain groups (). Results in multiple tokens from groups matched <br/> Defaults to \\A([^\\s\\p{L}$\\.]*)") matches non-letters at the beginning of the token like '"', '('
        </td>
 </tr>

 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#3-Infix-Patterns"> setSuffixPattern </a> </td> 
        <td> <b> regex pattern</b> to match tokens that endwith a pattern. It must end with \\z to signify the end of the match and must contain groups (). Results in multiple tokens based on matched groups. <br/> Defaults to ([^\\s\\p{L}]?)([^\\s\\p{L}]*)\\z") matches non letters at the end of the token.
        </td>
 </tr>

</table>   

<br/>

# Examples
A `document` type is a prerequisite for the tokenizer.
```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

val df = spark.createDataFrame(Seq((1,"New York City"))).toDF("id","text")

val documentAssembler = new DocumentAssembler()
                            .setInputCol("text")
                            .setOutputCol("document")
                            .setIdCol("id")

val doc = documentAssembler.transform(df)
```
## 1. Basic Tokenizer
```scala
val tokenizer = new Tokenizer()
                    .setInputCols("document")
                    .setOutputCol("tokens")

val tokens = tokenizer.transform(doc)

tokens.show()

//expected output: "New","York", "City"
```


## 2. Composite Tokens
```scala
// chain with tokenizer  in 1) above
tokenizer.setCompositeTokens(Array("New York City"))

val tokens = tokenizer.transform(doc)

tokens.show()

//expected output: "New York City"
```

## 3. Suffix Patterns 
Create sub-tokens from a target tokens by matching the end of token.
```scala
// chain with tokenizer in 1) above

tokenizer.setSuffixPattern("(y)\\z")

val tokens = tokenizer.transform(doc)

tokens.show()

//expected output: "New", "York", "Cit", "y"

```
<!-- ## 3. Infix Patterns
## 4. Prefix Patterns
-->

Questions:
What are we trying to achieve with additional Patterns,
- infixPattern: specify additional words that shouldn't be tokenized e.g. "weren't" ??. 
 correction: match patterns within a single target token.
- prefixPattern: specify tokens based on what they startWith.
- suffixPattern: specify tokens based on what they endWith.
- addInfixPattern & setInfixPatterns
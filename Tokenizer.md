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
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#1-basic-tokenizer">setTargetPattern</a> </td> 
        <td> <b>Regex pattern</b> that defines the patterns to grab from text as tokens. Defaults \\S+ - meaning anything not NOT Space. _this is counter intuitive to Spark's regexTokenizer where you essentially specify the token splitter pattern and not the token pattern_</td>
 </tr>
 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#2-composite-tokens">setCompositeTokens</a> </td> 
        <td> <b>array of strings</b> that shouldn't be split during tokenization. _conflicts with \\w+ targetPattern_ <br/>
         setCompositeTokens(Array("New York City", "Manchester United"))
        </td>
 </tr>
<tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#5-infix-patterns"> setInfixPatterns </a> </td> 
        <td> <b>array of regex patterns</b> that match tokens within a single target. groups identify different sub-tokens. <br/> e.g "(\\p{L}+)(n't\\b)", // Weren't -> http://rubular.com/r/coeYJFt8eM <br/>
        see example below for defaults
        </td>
 </tr>
<tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#5-infix-patterns"> addInfixPattern </a> </td> 
        <td> add <b>regex pattern</b>  to infix patterns that should match tokens within a single target. groups identify different sub-tokens. 
        </td>
 </tr>
 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#3-prefix-patterns"> setPrefixPattern </a></td> 
        <td> <b>regex pattern</b> to match tokens that startwith a pattern. It must begin with \\A the signify the start of the match and must contain groups (). Results in multiple tokens from groups matched <br/> Defaults to \\A([^\\s\\p{L}$\\.]*)") matches non-letters at the beginning of the token like '"', '('
        </td>
 </tr>

 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#4-suffix-patterns"> setSuffixPattern</a> </td> 
        <td> <b> regex pattern</b> to match tokens that endwith a pattern. It must end with \\z to signify the end of the match and must contain groups(). Results in multiple tokens based on matched groups. <br/> Defaults to ([^\\s\\p{L}]?)([^\\s\\p{L}]*)\\z") matches non letters at the end of the token.
        </td>
 </tr>

 <tr>
        <td> <a href = "https://github.com/easimadi/spark-nlp/wiki/Tokenizer#5-infix-patterns"> getInfixPatterns</a> </td> 
        <td> Get the Array of Infix patterns.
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

val df = spark.createDataFrame(Seq(
                                   (1,"New York City"), // for composite tokens
                                   (2,"PreToken"),  // for prefix pattern
                                   (3,"TokenSuffix"), // for suffix pattern
                                   (4,"weren't U.S.A foo-bar-foo I'LL") // for infix pattern
                                   )
                               ).toDF("id","text")

val documentAssembler = new DocumentAssembler()
                            .setInputCol("text")
                            .setOutputCol("document")
                            .setIdCol("id")

val doc = documentAssembler.transform(df)
```
## 1. Basic Tokenizer
```scala
//Default targetPattern: "\\S+" i.e. match any non-space character

val tokenizer = new Tokenizer()
                    .setInputCols("document")
                    .setOutputCol("tokens")
val tokens = tokenizer.transform(doc)

tokens.show()
//Input: "New York City"
//expected output: ["New","York", "City"]
```


## 2. Composite Tokens
```scala
// chain with tokenizer  in 1) above
tokenizer.setCompositeTokens(Array("New York City"))
val tokens = tokenizer.transform(doc)

tokens.show()
//Input: "New York City"
//expected output: ["New York City"]
```

## 3. Prefix Patterns
Create a separate Token from a target token for each prefix group that is matched. remember to start pattern with `\\A` to signify start of string.
```scala
//Default prefixPattern: "\\A([^\\s\\p{L}\\d\\$\\.#]*)" e.g "(Token" -> ["(", "Token"]

tokenizer.setPrefixPattern("\\A(Prefix)")
val tokens = tokenizer.transform(doc)

tokens.show()
//Input: "PrefixToken"
//expected output: ["Prefix", "Token"]
```

## 4. Suffix Patterns 
Create a separate sub-Token from a target token for each suffix group that is matched. remember to end pattern with `\\z` to signify end of string.
```scala
// chain with tokenizer in 1) above
//Default Pattern: "([^\\s\\p{L}\\d]?)([^\\s\\p{L}\\d]*)\\z"  e.g. "Token)" -> "Token",")"
//Returns a separate token for a target token that ends with the suffix pattern.

tokenizer.setSuffixPattern("(Suffix)\\z")
val tokens = tokenizer.transform(doc)

tokens.show()
//Input: "TokenSuffix"
//expected output: ["Token", "Suffix"]

```


## 5. Infix Patterns 
Create (sub-)token by matching patterns within the target token. This pattern is used to keep/seperate exceptional tokens e.g "U.S.A" -> ["U.S.A"], "weren't" -> ["were","n't"] these are catered for in the default pattern.

```scala
// chain with tokenizer in 1) above
/* Default infixPatterns: Array(
    "([\\$#]?\\d+(?:[^\\s\\d]{1}\\d+)*)", // Money, Phone number and dates -> http://rubular.com/r/ihCCgJiX4e
    "((?:\\p{L}+\\.)+)", // Abbreviations -> http://rubular.com/r/cRBtGuLlF6
    "(\\p{L}+)(n't\\b)", // Weren't -> http://rubular.com/r/coeYJFt8eM
    "(\\p{L}+)('{1}\\p{L}+)", // I'll -> http://rubular.com/r/N84PYwYjQp
    "((?:\\p{L}+[^\\s\\p{L}]{1})+\\p{L}+)", // foo-bar -> http://rubular.com/r/wOvQcey9e3
    "([\\p{L}\\w]+)" // basic word token
  )  */

tokenizer.addInfixfixPattern("(\\p{L}+)('{1}\\p{L}+)")
val tokens = tokenizer.transform(doc)

tokens.show()
//Input: "I'LL"
//expected output: ["I", "LL"]

// get infix patterns
tokenizer.getInfixPattern

// overwrite default infix Patterns
tokenizer.setInfixPatterns(Array("(\\p{L}+)('{1}\\p{L}+)"))
tokenizer.getInfixPattern
//Expected output: Array("(\\p{L}+)('{1}\\p{L}+)")

```






Questions:
What are we trying to achieve with additional Patterns,
- infixPattern: specify additional words that shouldn't be tokenized e.g. "weren't" ??. 
 correction: match patterns within a single target token.
- prefixPattern: specify tokens based on what they startWith.
- suffixPattern: specify tokens based on what they endWith.
- addInfixPattern & setInfixPatterns
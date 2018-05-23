_**status: ongoing**_

The tokenizer splits sentences or documents into its individual tokens. The spark-nlp Tokenizer includes additional capability to exclude phrases or chunks that should not be tokenized among other features discussed below.
- [Requires](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#requires)
- [Output](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#outputs)
- [Parameters](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#parameter-setters-&-getters)  
[`setInputCol`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#setinputcol) [`setOutputCol`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#setoutputcol) [`setTargetPattern`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#settargetpattern) [`setInfixPattern`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#setinfixpattern) [`setPrefixPattern`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#setprefixpattern) [`setSuffixPattern`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#setsuffixpattern) [`getSuffixPattern`](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#getsuffixpattern)    
- [Examples](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#examples)

Requires
---
`document` type annotation

Outputs
---
`token` type annotation
  
<br/>
<br/>

**Parameter Setters & Getters**
***
[setInputCol](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#1-basic-tokenizer)
---
set the `document` type input column to be annotated  

[setOutputCol](https://github.com/easimadi/spark-nlp/wiki/Tokenizer#1-basic-tokenizer)
---
set the `token` Annotation type output column to hold the output annotation   

setTargetPattern
---	
set Regex pattern that defines the patterns to grab from text as tokens. Defaults `\\S+` - meaning anything not NOT Space.    
_this is counter intuitive to Spark's regexTokenizer where you essentially specify the token splitter pattern and not the token pattern_  

setCompositeTokens
---	
set an array of strings that shouldn't be split during tokenization. _NB: conflicts with `\\w+` `targetPattern`_ 
```scala 
setCompositeTokens(Array("New York City", "Manchester United"))
```  

setInfixPatterns (advanced)
---
set Infix patterns 	
array of regex patterns that match tokens within a single target. groups identify different sub-tokens.
_essentially specifies tokens that should be considered as single unit_ 
e.g `"(\\p{L}+)(n't\\b)", // Weren't -> http://rubular.com/r/coeYJFt8eM`
see example below for defaults

addInfixPattern (advanced)
---
add regex pattern to infix patterns that should match tokens within a single target. groups identify different sub-tokens.

setPrefixPattern (advanced)
---  
set regex pattern to match at the start of the token. It must begin with `\\A` that signifies the start of the match and must contain groups(). Results in multiple tokens from groups matched 
Defaults to `\\A([^\\s\\p{L}$\\.]*)")` matches non-letters at the beginning of the token like `'"', '('`

setSuffixPattern (advanced)
---  	
set regex pattern to match at the end of the token. It must end with `\\z` to signify the end of the match and must contain groups(). Results in multiple tokens based on matched groups. 
Defaults to `([^\\s\\p{L}]?)([^\\s\\p{L}]*)\\z")` matches non letters at the end of the token.

getInfixPatterns	
---
Get the Array of Infix patterns.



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

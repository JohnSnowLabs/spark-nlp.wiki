**status: ongoing**

This annotator generates Lemmas from tokens. The current implementation optionally requires you to provide a lemma -> token dictionary. In future we hope to support true lemmatization which takes into account Parts Of Speech tag in addition to you being able to load your own the lemma dictionary.[Here](https://raw.githubusercontent.com/JohnSnowLabs/spark-nlp/master/src/main/resources/lemma-corpus/AntBNC_lemmas_ver_001.txt) is the default lemma dictionary

Lemmatizer is an estimator meaning you need to `fit` before you can perform a `transform` on the resulting model.



sample of lemma -> token dictionary.  
`lemma 'KeyDelimiter (->)' Token1 'ValueDelimiter (\t)' Token2` 
```
understand	->	understands	understand	understood	understanding
under-stand	->	under-standing	under-stand
understate	->	understated	understate	understates	understating
```
save and reference lemma dictionary when creating the Lemmatizer.

<br/>

# Description

  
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
        <td> <a href ="https://github.com/easimadi/spark-nlp/wiki/Normalizer/_edit#2-normalizer-with-pattern"> setDictionary </a> </td> 
        <td> Optional <b>ExternalResource</b> that specifies the path to your lemma dictionary. <br/>This dictionary will overwrite the default </td>
 </tr>
 <tr>
        <td> Note </td> 
        <td> Estimator </td>
 </tr>

</table>


<br/>

# Examples
The Lemmatizer requires tokens.
```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

val df = spark.createDataFrame(Seq((1,"helper helping helps helped helpful")))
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
//Input: "helper helping helps helped helpful"
//Expected Output: ["helper", "helping", "helps", "helped", "helpful"]
```

## 1. Basic Lemmatizer

```scala
val lemmatizer = new Lemmatizer()
                  .setInputCols("tokens")
                  .setOutputCol("lemmas")

val lemmatizerModel = lemmatizer.fit(tokensDF)
val lemmaDF = lemmatizerModel.tranform(tokensDF)
lemmaDF.show()

//Input: ["helper", "helping", "helps", "helped", "helpful"]
//Expected Output: ["helper", "help", "help", "help", "helpful"]
```

## 2. Lemmatizer Set Dictionary
You can set a custom dictionary for your lemmatizer. NOTE that this dictionary overwrites the default dictionary. Assuming we wanted lemmatizer for above example so that "helpful" is lemmatized to "help"

```
/*
 ---lemmadict.txt
help -> helpful
*/
import com.johnsnowlabs.nlp.util.io.{ExternalResource, ResourceHelper, ReadAs}

//using lemmatizer from example 1.
lemmatizer.setDictionary(ExternalResource("/mnt/dataset/sparknlp/lemma_dict.txt", ReadAs.LINE_BY_LINE, options = Map("keyDelimiter" -> "->", "valueDelimiter" -> "\t")))

val lemmatizerModel = lemmatizer.fit(tokensDF)
val lemmas = lemmatizerModel.transform(tokensDF)

lemmas.show()
//Input: ["helper", "helping", "helps", "helped", "helpful"]
//Expected Output: ["helper", "helping", "helps", "helped", "help"]
// because the dictionary contains only help -> helpful

```
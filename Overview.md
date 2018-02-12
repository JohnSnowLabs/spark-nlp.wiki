Apache Spark's machine learning library (MLlib) comes with an **RDD-Based API** `spark.mllib` (now [Spark 2+] in maintenance mode,expected to be deprecated in Spark 3.0) and **Dataframe-Based API** `spark.ml` (which is now the primary API).   

`spark-nlp` library is built for the **Dataframe-based API** and makes use of its high-level structures -  `transformer`, `estimator` and `pipeline` (see [Spark Documentation](https://spark.apache.org/docs/latest/ml-guide.html) for details) 

`transformer` and `estimator` are spark's highlevel datatypes - essentially functions that take in a dataframe and output a new dataframe usually by appending new column(s). Typically feature `transformer` are those functions that do not require an initial pass (training) before outputting the resulting dataframe e.g. tokenizer.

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

Some transformations require and initial pass (training) over the data before computing the new dataframe. `estimator` enable spark to support this using `.fit()` method which results in a `model` which is a `transformer`. This transformer can then be used to generate the new dataframe just like the standard transformer. e.g. CountVectorizer  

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

As you may already have noticed, Spark already comes with some text processing capability for Machine learning. spark-nlp is designed to complement this and provide more advanced Natural Language Processing features. Table 1 below.

|Spark-NLP |Spark ML |
|----------|---------|
|Document Assembler|Tokenizer|
|Tokenizer|stopword remover|
|Normalizer|TF_IDF|
|Stemmer|Hashing TF|
|Lemmatizer|Count Vectorizer|
|Regex Matcher|Topic Modelling|
|Entity Extractor|Distance Calculations|
|Date Matcher|n-grams|
|Sentence Detector||
|Part of Speech Tagger||
|Vivekn Sentiment Detector||
|Rule based Sentiment Detector||
|Named Entity Recognition CRF||
|Spell Checker||
|Assertion Status||
|Finisher ||

## Data Model
Spark-NLP's transformations result in annotations.
There X main types of annotations namely.....
These annotations can be found in the output column of the result dataframe and possess the general schema below.


This page provides an over of the library and how it complements sparks text processing capabilities.
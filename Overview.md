# How does Spark-NLP integrate with Spark?
Apache Spark's Machine Learning library (MLlib) comes with an **RDD-Based API** `spark.mllib` (which is in maintenance mode, expected to be deprecated in Spark 3.0) and **Dataframe-Based API** `spark.ml` (which is now the primary API).   

`spark-nlp` library is built for the **Dataframe-based API** and makes use of its high-level structures -  `transformer`, `estimator` and `pipeline` (see [Spark Documentation](https://spark.apache.org/docs/latest/ml-guide.html) for details) 

# Transformations
Spark ships with two main transformers namely `transformer` and `estimator`. These are spark's highlevel datatypes - essentially 'functions that take in a dataframe and output a new dataframe usually by appending new column(s).  

Typically feature [`transformer`](https://github.com/easimadi/spark-nlp/wiki/Transformers) are those 'functions that do not require an initial pass (training) [no `.fit()` method] over the data before outputting the resulting dataframe e.g. tokenizer.

Some transformations require and initial pass (training) over the data before computing the resulting dataframe.   The [`estimator`](https://github.com/easimadi/spark-nlp/wiki/Estimators) datatype enables spark to support this using `.fit()` method which results in a `model` which is a `transformer`.   This transformer can then be used to generate the new dataframe just like the standard transformer. e.g. CountVectorizer  

## Example Transformations
As you may already have noticed, Spark already comes with some text processing capability for Machine learning. spark-nlp is designed to complement these and provide more advanced Natural Language Processing features. See Table 1 below.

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

# Data Model
Spark-NLP's transformations result in annotations.There X main types of annotations are `document`, `sentence`, `token` .....   
These annotations can be found in the output column of the result dataframe and possess the general schema below.  

![Annotator Schema](https://github.com/easimadi/spark-nlp/blob/master/docs/assets/images/Screenshot%20from%202018-02-12%2020-25-52.png)
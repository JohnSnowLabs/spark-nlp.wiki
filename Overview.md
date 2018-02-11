Apache Spark's machine learning library (MLlib) comes with an **RDD-Based API** `spark.mllib` (now [Spark 2+] in maintenance mode,expected to be deprecated in Spark 3.0) and **Dataframe-Based API** `spark.ml` (which is now the primary API).   

`spark-nlp` library is built for the **Dataframe-based API** and makes use of its high-level structures of `transformer`s, `estimator`s and `pipeline`s (see [Spark Documentation](https://spark.apache.org/docs/latest/ml-guide.html) for details) 

Spark already comes with some text processing capability for Machine learning spark-nlp is designed to complement this and provide more advanced Natural Language Processing features. Table 1 below highlights some of these functionality.


Data Model??



- Spark ML intro

- Compare nlp vs sparkml-text

This page provides an over of the library and how it complements sparks text processing capabilities.
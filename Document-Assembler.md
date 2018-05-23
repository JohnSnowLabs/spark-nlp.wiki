The Document Assembler can be considered the entry point of annotations. It takes a textual column and transforms it into a `document` type annotation which can be consumed by other annotators downstream.
- [Requires](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#requires)
- [Outputs](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#outputs)
- [Parameter Setters](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#parameter-setters)  
[`setInputCol`](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#setinputcol) [`setOutputCol`](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#setoutputcol) [`setIdCol`](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#setidcol) [`setMetadataCol`](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#setmetadatacol)
- [Examples](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#examples)


<br/>

Requires
---	
`String` type

Outputs
---
`document` type annotation
<br/>

# Parameter Setters

[setInputCol](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#examples)
---	
`String` type input column to be annotated

[setOutputCol](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#examples)
---	
`document` Annotation type output column to hold the output annotation

[setIdCol](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#examples)
---	
Optional `String` type column of id information which becomes part of the metadata in the resulting dataframe

[setMetadataCol](https://github.com/easimadi/spark-nlp/wiki/Document-Assembler#examples)
---	
Optional `Map` type column containing metadata

<br/>

# Examples

### DocumentAssembler Scala Example
```scala
import com.johnsnowlabs.nlp._
import com.johnsnowlabs.nlp.annotators._
import org.apache.spark.ml.Pipeline

val df = spark.createDataFrame(Seq((1,"This is our first document",Map("date" -> "2018-01-15","authur" -> "david")),
                                   (2,"this is our sencond document. It has two sentences so lets check",Map("date" -> "2018-01-16","authur" -> "saif")))).toDF("id","text","meta")

val documentAssembler = new DocumentAssembler()  
                            .setInputCol("text")  
                            .setOutputCol("document")  
                            .setIdCol("id")  
                            .setMetadataCol("meta")  

val doc = documentAssembler.transform(df)
```

<br/>

### Input Dataframe  
# ![](https://github.com/easimadi/spark-nlp/blob/master/docs/assets/images/Screenshot%20from%202018-02-12%2022-37-48.png) 

<br/>

### Output Dataframe  
![Output Dataframe](https://github.com/easimadi/spark-nlp/blob/master/docs/assets/images/Screenshot%20from%202018-02-12%2022-44-18.png)
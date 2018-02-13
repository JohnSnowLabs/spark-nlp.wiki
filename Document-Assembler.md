The Document Assembler can be considered the entry point of annotations. It takes a textual column and transforms it into a `document` type annotation which can be consumed by other annotators downstream.
<br/>
<br/>
<table> 
<tr>
        <td> <b>Requires</b> </td> 
        <td> String type </td>
</tr>
<tr>
        <td> <b>Outputs</b> </td> 
        <td> Document type annotation </td>
</tr>
 <tr>
        <th colspan="2" align="center"> Parameter Setters</th>
 </tr>
 <tr>
        <td> setInputCol </td> 
        <td> <b>String type</b> input column to be annotated </td>
 </tr>
 <tr>
        <td> setOutputCol </td> 
        <td> <b>Document Annotation type</b> output column to hold the output annotation </td>
 </tr>
 <tr>
        <td> setIdCol </td> 
        <td> Optional <b>String type</b> column of id information which becomes part of the metadata in the resulting dataframe </td>
 </tr>
 <tr>
        <td> setMetadataCol </td> 
        <td> Optional <b>Map type</b> column containing metadata </td>
 </tr>

</table>   
<br/>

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
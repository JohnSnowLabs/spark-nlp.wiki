The tokenizer splits sentences or documents into its individual tokens. The spark-nlp Tokenizer includes additional capability to exclude phrases or chunks that should not be tokenized among other features discussed below.

<br/>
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
        <td> setInputCol </td> 
        <td> <b>Document type</b> input column to be annotated </td>
 </tr>
 <tr>
        <td> setOutputCol </td> 
        <td> <b>Token Annotation type</b> output column to hold the output annotation </td>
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

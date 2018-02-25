<font color="red"> Status: Ongoing </font>

The Normalizer is used to clean up tokens by removing unwanted characters and has the option to convert all tokens to lower case.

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
        <td> setInputCol </td> 
        <td> <b>Token annotation type</b> input column name (string) to be cleaned </td>
 </tr>
 <tr>
        <td> setOutputCol </td> 
        <td> <b>Token annotation type</b> output column name (string) to hold the output annotation </td>
 </tr>
 <tr>
        <td> setPattern </td> 
        <td> Optional <b>regex pattern</b> matches that would be removed. <br/> Default: '[^\pL+]' any non-language character will be removed including numbers. </td>
 </tr>
 <tr>
        <td> setLowercase </td> 
        <td> Optional <b>Boolean</b> when set to `true` will return lowercase form of the input token.<br/>
Default: true </td>
 </tr>

</table>


## Examples



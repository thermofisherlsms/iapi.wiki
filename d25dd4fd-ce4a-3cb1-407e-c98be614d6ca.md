# ITableColumnDescription Properties
 

The <a href="05d2e62f-4cc6-7169-8c41-c0304675d104">ITableColumnDescription</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="35f5e344-04d2-975d-c291-54ace1dea730">AcceptedHeaderNames</a></td><td>
Get all alternate names to the header of the column. The standard name is returned in <a href="f10aa7ae-87c1-f5d5-e1ee-d87ca6da738c">Name</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="5a73ed60-da74-f131-3df6-85434f588672">DefaultValue</a></td><td>
This value will be the default value for the argument or the empty string if it is unknown.
 (Inherited from <a href="eecd091c-ecc9-eeae-c104-472446cba731">IParameterDescription</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="f9f0f7a5-6471-b5b8-0f36-0fac9cdf195e">Help</a></td><td>
This returns the empty string or some help about the command/property.
 (Inherited from <a href="eecd091c-ecc9-eeae-c104-472446cba731">IParameterDescription</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="f10aa7ae-87c1-f5d5-e1ee-d87ca6da738c">Name</a></td><td>
This is the name of the command/property this parameter description belongs to.
 (Inherited from <a href="eecd091c-ecc9-eeae-c104-472446cba731">IParameterDescription</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="8ef6fa8a-08a7-e7af-392b-85230c7c7314">Optional</a></td><td>
Returns whether the column is optional.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="234ac48d-9fe2-6b8d-8b25-dcbd08b7a565">Selection</a></td><td>
The selection is a little bit complicated. It can have these values:
&nbsp;<table><tr><th>value/example</th><th>description</th></tr><tr><td>empty</td><td>This empty string is allowed and doesn't allow the user any selection</td></tr><tr><td>string</td><td>This special value (verbatim "string") allows the user to enter an arbitrary string</td></tr><tr><td>num1-num2</td><td>Integer selection between num1 and num2 inclusively</td></tr><tr><td>num1.frac-num2.frac</td><td>Floating point selection between num1.frac and num2.frac inclusively, frac may be "0"</td></tr><tr><td>selection1,selection2,...</td><td>lets the user select one of the shown values</td></tr></table>&nbsp;
(Inherited from <a href="eecd091c-ecc9-eeae-c104-472446cba731">IParameterDescription</a>.)</td></tr></table>&nbsp;
<a href="#itablecolumndescription-properties">Back to Top</a>

## See Also


#### Reference
<a href="05d2e62f-4cc6-7169-8c41-c0304675d104">ITableColumnDescription Interface</a><br /><a href="f24b5f79-c08d-1f14-bfd1-b7704a06cb68">Thermo.Interfaces.InstrumentAccess_V1.Control.Methods Namespace</a><br />
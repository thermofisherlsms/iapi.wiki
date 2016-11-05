# ICustomScan Properties
 

The <a href="8a19c220-1ed2-a846-61bb-3867b38c2b68">ICustomScan</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="288b95c4-6c4a-a26c-4c4e-52e81b559fb9">RunningNumber</a></td><td>
This number will be passed along with the scan job and can be used to identify it later when the acquired scan results arrive. 0 is a reserved value. The default value is 1. 
A change of Values can be identified in <a href="093a7493-1ae9-451a-acaf-2b4a9b6d8c09">Trailer</a>.TryGetValue("Access id:", ...).

 (Inherited from <a href="60aac590-85ec-4c02-ab7e-3c279fd39b47">IScanDefinition</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="7ea06df9-21f3-d16b-1f84-8906ec22bc9a">SingleProcessingDelay</a></td><td>
The instrument will not execute any further custom scan if this property is positive until the delay has expired or a new custom scan has been defined. 
The unit of this property is seconds and possible values are between 0 and 600 inclusively. The default value is 0.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="92bbe342-cfc7-47fc-2a19-af198d704da8">Values</a></td><td>
Get access to the value set. Any value nor defined will be replaced by the value defined in the default scan. 
Illegal values will be ignored, values out of range will not be accepted.

The set of possible values can be queried by accessing PossibleParameters in <a href="0c854b9f-4a09-fe9a-3899-31c87ec5deff">IScans</a>. The key must be an <a href="eecd091c-ecc9-eeae-c104-472446cba731">IParameterDescription</a> Name, the value must match the Selection definition.

 (Inherited from <a href="60aac590-85ec-4c02-ab7e-3c279fd39b47">IScanDefinition</a>.)</td></tr></table>&nbsp;
<a href="#icustomscan-properties">Back to Top</a>

## See Also


#### Reference
<a href="8a19c220-1ed2-a846-61bb-3867b38c2b68">ICustomScan Interface</a><br /><a href="b1af34c5-ba09-f997-e453-b0e3621a518f">Thermo.Interfaces.InstrumentAccess_V1.Control.Scans Namespace</a><br />
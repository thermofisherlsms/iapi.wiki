# IScans.SetRepetitionScan Method 
 

Define or replace the repetition scan to be performed. 
The scan may be partially defined in which case the properties of the previously executed scan will be used. At least one property needs to be specified.


**Namespace:**&nbsp;<a href="b1af34c5-ba09-f997-e453-b0e3621a518f">Thermo.Interfaces.InstrumentAccess_V1.Control.Scans</a><br />**Assembly:**&nbsp;API-2.0 (in API-2.0.dll) Version: 1.0.0.13 (1.0.0.13)

## Syntax

**C#**<br />
``` C#
bool SetRepetitionScan(
	IRepeatingScan scan
)
```

**VB**<br />
``` VB
Function SetRepetitionScan ( 
	scan As IRepeatingScan
) As Boolean
```

**C++**<br />
``` C++
bool SetRepetitionScan(
	IRepeatingScan^ scan
)
```

**F#**<br />
``` F#
abstract SetRepetitionScan : 
        scan : IRepeatingScan -> bool 

```


#### Parameters
&nbsp;<dl><dt>scan</dt><dd>Type: <a href="968009f9-85b5-44ab-0a7f-2dc9e36c44eb">Thermo.Interfaces.InstrumentAccess_V1.Control.Scans.IRepeatingScan</a><br />object containing new default scan definitions</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the command has been sent to the instrument, false otherwise

## See Also


#### Reference
<a href="0c854b9f-4a09-fe9a-3899-31c87ec5deff">IScans Interface</a><br /><a href="b1af34c5-ba09-f997-e453-b0e3621a518f">Thermo.Interfaces.InstrumentAccess_V1.Control.Scans Namespace</a><br />
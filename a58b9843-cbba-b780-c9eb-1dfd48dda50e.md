# ISyringePumpControl.SetDiameter Method 
 

This attempts to set the syringe diameter. The next call to Start (or Toggle) will attempt to apply this value. If the pump successfully sets the value, the Diameter property will be updated accordingly.

**Namespace:**&nbsp;<a href="517bb0f8-64d8-695f-6b2d-bc1481716cfc">Thermo.Interfaces.FusionAccess_V1.Control.Peripherals</a><br />**Assembly:**&nbsp;Fusion.API-1.0 (in Fusion.API-1.0.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
void SetDiameter(
	double diameter
)
```

**VB**<br />
``` VB
Sub SetDiameter ( 
	diameter As Double
)
```

**C++**<br />
``` C++
void SetDiameter(
	double diameter
)
```

**F#**<br />
``` F#
abstract SetDiameter : 
        diameter : float -> unit 

```


#### Parameters
&nbsp;<dl><dt>diameter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The diameter to set</dd></dl>

## See Also


#### Reference
<a href="afd286ce-c7e9-e54b-7672-f0249e87426e">ISyringePumpControl Interface</a><br /><a href="517bb0f8-64d8-695f-6b2d-bc1481716cfc">Thermo.Interfaces.FusionAccess_V1.Control.Peripherals Namespace</a><br />
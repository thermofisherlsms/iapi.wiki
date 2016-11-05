# ISpectrum.Centroids Property 
 

Get access to the centroids and further information to those peaks. An empty enumeration is returned if centroid information is not present. This value will not be null.

**Namespace:**&nbsp;<a href="d46e1118-4076-3b81-9c43-91b2ff9d3a45">Thermo.Interfaces.SpectrumFormat_V1</a><br />**Assembly:**&nbsp;Spectrum-1.0 (in Spectrum-1.0.dll) Version: 1.0.0.13 (1.0.0.13)

## Syntax

**C#**<br />
``` C#
IEnumerable<ICentroid> Centroids { get; }
```

**VB**<br />
``` VB
ReadOnly Property Centroids As IEnumerable(Of ICentroid)
	Get
```

**C++**<br />
``` C++
property IEnumerable<ICentroid^>^ Centroids {
	IEnumerable<ICentroid^>^ get ();
}
```

**F#**<br />
``` F#
abstract Centroids : IEnumerable<ICentroid> with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="fe17413a-3403-90a0-84fd-1424d02537d8">ICentroid</a>)

## See Also


#### Reference
<a href="5a6c8a24-3c3c-0aa4-3c9e-6045bb0d1c4b">ISpectrum Interface</a><br /><a href="d46e1118-4076-3b81-9c43-91b2ff9d3a45">Thermo.Interfaces.SpectrumFormat_V1 Namespace</a><br />
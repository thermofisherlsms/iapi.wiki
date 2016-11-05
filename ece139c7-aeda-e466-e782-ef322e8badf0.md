# MsScanEventArgs Class
 

This implementation of EventArgs carries an <a href="f153dcab-e4e2-3b64-5dbf-d04213fab0a3">IMsScan</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Thermo.Interfaces.InstrumentAccess_V1.MsScanContainer.MsScanEventArgs<br />
**Namespace:**&nbsp;<a href="86724a86-8f90-09c1-3a55-716f21326fe4">Thermo.Interfaces.InstrumentAccess_V1.MsScanContainer</a><br />**Assembly:**&nbsp;API-2.0 (in API-2.0.dll) Version: 1.0.0.13 (1.0.0.13)

## Syntax

**C#**<br />
``` C#
public abstract class MsScanEventArgs : EventArgs
```

**VB**<br />
``` VB
Public MustInherit Class MsScanEventArgs
	Inherits EventArgs
```

**C++**<br />
``` C++
public ref class MsScanEventArgs abstract : public EventArgs
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type MsScanEventArgs =  
    class
        inherit EventArgs
    end
```

The MsScanEventArgs type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="5252f3e4-34f8-ab16-4167-bc1a1a59990a">MsScanEventArgs</a></td><td>
Create a new MsScanEventArgs.</td></tr></table>&nbsp;
<a href="#msscaneventargs-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="4197d2b4-7c79-3c27-e7d7-67e9d927336e">GetScan</a></td><td>
Get the scan that has just arrived from the instrument. It has replaced already the LastScan in the <a href="25a513ae-e1d1-c8e6-d93a-978cbb684ec3">IMsScanContainer</a>. 
Note that accessing this method forces the consumer to dispose the item as soon as possible in order to free its shared memory resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#msscaneventargs-class">Back to Top</a>

## Remarks
See <a href="25a513ae-e1d1-c8e6-d93a-978cbb684ec3">IMsScanContainer</a> for an example how this class can be used. 
An instance of this class will be created by <a href="52da68d1-7ce2-0d14-957d-f3f4212637b7">MsScanArrived</a>.


## See Also


#### Reference
<a href="86724a86-8f90-09c1-3a55-716f21326fe4">Thermo.Interfaces.InstrumentAccess_V1.MsScanContainer Namespace</a><br />
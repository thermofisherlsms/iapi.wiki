# IValue Interface
 

This interface describes the methods and properties of a value. An IValue is a representation of a value of various purposes in the instrument. 
The content of the value can be taken from the property <a href="1d552864-5e7f-8dcd-a663-d76feb7c686b">Content</a>.

A request for a value change will be sent to the instrument by using <a href="f20f8db1-d977-2503-cbe4-4b9d1dca408f">Set(String)</a>, but there is no guarantee for acceptance or execution at all. The <a href="1d552864-5e7f-8dcd-a663-d76feb7c686b">Content</a> or other values can be observed to test for a proper response.


**Namespace:**&nbsp;<a href="6d9a8936-4fab-b59f-be1e-cfbda47eb203">Thermo.Interfaces.InstrumentAccess_V1.Control.InstrumentValues</a><br />**Assembly:**&nbsp;API-2.0 (in API-2.0.dll) Version: 1.0.0.13 (1.0.0.13)

## Syntax

**C#**<br />
``` C#
public interface IValue : IReadback, IDisposable
```

**VB**<br />
``` VB
Public Interface IValue
	Inherits IReadback, IDisposable
```

**C++**<br />
``` C++
public interface class IValue : IReadback, 
	IDisposable
```

**F#**<br />
``` F#
type IValue =  
    interface
        interface IReadback
        interface IDisposable
    end
```

The IValue type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="1d552864-5e7f-8dcd-a663-d76feb7c686b">Content</a></td><td>
Get access to the content of the readback. The access to this property is sufficient in most cases, but for values that change frequently like logging information it might be better to rely on the information passed along by the <a href="42f080ff-19e0-a599-718c-0dcb7a6a16a0">ContentChanged</a> event.
 (Inherited from <a href="42c6b6f4-d755-ccf3-f4aa-f9f61114be93">IReadback</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="0407e3e7-51fb-a5d6-83ac-531ca57295b3">Id</a></td><td>
Get access to the ID of the value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="04e32e1b-9c8c-2dc2-083c-dc8ba42dbd92">Name</a></td><td>
Get access to the name of the value.
 (Inherited from <a href="42c6b6f4-d755-ccf3-f4aa-f9f61114be93">IReadback</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="a3bb7681-fca0-72ad-2707-fc210b8fc211">SetParameterDescription</a></td><td>
Get a description about the parameter to the set access to a list of available commands. The list may change if the user role changes. Any executed command name will be tested against this list. 
The commands will be null if the instrument is not connected or if the IValue is unknown to the instrument or if <a href="f20f8db1-d977-2503-cbe4-4b9d1dca408f">Set(String)</a> cannot be performed for this value.</td></tr></table>&nbsp;
<a href="#ivalue-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="f20f8db1-d977-2503-cbe4-4b9d1dca408f">Set</a></td><td>
Set the content of the value. The command will be verified using <a href="a3bb7681-fca0-72ad-2707-fc210b8fc211">SetParameterDescription</a>.</td></tr></table>&nbsp;
<a href="#ivalue-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="42f080ff-19e0-a599-718c-0dcb7a6a16a0">ContentChanged</a></td><td>
This event will be fired when the content of the readback has changed. The calling thread should not be blocked by complex actions. A long-term data processing should move the processing into a separate thread and copy the content of this event into a queue.
 (Inherited from <a href="42c6b6f4-d755-ccf3-f4aa-f9f61114be93">IReadback</a>.)</td></tr></table>&nbsp;
<a href="#ivalue-interface">Back to Top</a>

## Remarks
See <a href="b1f6c23b-789d-e995-c4da-213cdb7ceba6">IInstrumentValues</a> for an example how this interface can be used. 
An instance of this class will be created by <a href="bd00dd06-6f83-fad3-b194-4c0bc9d76437">Get(UInt64)</a> or by <a href="7a06aac8-e668-4f9d-f76d-95ff9dee1f8f">Get(String)</a>.


## See Also


#### Reference
<a href="6d9a8936-4fab-b59f-be1e-cfbda47eb203">Thermo.Interfaces.InstrumentAccess_V1.Control.InstrumentValues Namespace</a><br />
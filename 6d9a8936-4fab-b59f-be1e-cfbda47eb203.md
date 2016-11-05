# Thermo.Interfaces.InstrumentAccess_V1.Control.InstrumentValues Namespace
 

This namespace covers the direct control functionality that a user may have to manage an instrument. Such a control is not permitted all the time for each Value/Readback and allows the change of values individually. 
The use of this namespace should be avoided if individual scans should be placed. Better use the <a href="0c854b9f-4a09-fe9a-3899-31c87ec5deff">IScans</a> interface instead.

Obtain <a href="2604a246-a547-10d8-47e8-f62a319a02a9">IControl</a>.<a href="965d5e36-54ca-62e4-6488-c1b4a43501e2">InstrumentValues</a> to create the desired base class.



## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="b1f6c23b-789d-e995-c4da-213cdb7ceba6">IInstrumentValues</a></td><td>
IInstrumentValues allow access to instrument values on an individual basis. It is helpful for status control and direct value manipulation (e.g. system status, source voltages, etc). 
A synchroneous change of several scan-related elements should better be performed using <a href="0c854b9f-4a09-fe9a-3899-31c87ec5deff">IScans</a>.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="be83ddbc-837e-c5a4-7cf3-cb6e6e174eec">IValue</a></td><td>
This interface describes the methods and properties of a value. An IValue is a representation of a value of various purposes in the instrument. 
The content of the value can be taken from the property <a href="1d552864-5e7f-8dcd-a663-d76feb7c686b">Content</a>.

A request for a value change will be sent to the instrument by using <a href="f20f8db1-d977-2503-cbe4-4b9d1dca408f">Set(String)</a>, but there is no guarantee for acceptance or execution at all. The <a href="1d552864-5e7f-8dcd-a663-d76feb7c686b">Content</a> or other values can be observed to test for a proper response.</td></tr></table>&nbsp;

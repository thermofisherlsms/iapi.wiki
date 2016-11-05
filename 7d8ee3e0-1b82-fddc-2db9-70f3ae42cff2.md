# IValue Events
 

The <a href="be83ddbc-837e-c5a4-7cf3-cb6e6e174eec">IValue</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="42f080ff-19e0-a599-718c-0dcb7a6a16a0">ContentChanged</a></td><td>
This event will be fired when the content of the readback has changed. The calling thread should not be blocked by complex actions. A long-term data processing should move the processing into a separate thread and copy the content of this event into a queue.
 (Inherited from <a href="42c6b6f4-d755-ccf3-f4aa-f9f61114be93">IReadback</a>.)</td></tr></table>&nbsp;
<a href="#ivalue-events">Back to Top</a>

## See Also


#### Reference
<a href="be83ddbc-837e-c5a4-7cf3-cb6e6e174eec">IValue Interface</a><br /><a href="6d9a8936-4fab-b59f-be1e-cfbda47eb203">Thermo.Interfaces.InstrumentAccess_V1.Control.InstrumentValues Namespace</a><br />
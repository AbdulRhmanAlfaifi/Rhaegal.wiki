# How Rhaegal Extracts The Events Fields ?

Rhaegal parses all events to dictionary. Let's take the following event as an example:

```xml
<Event xmlns="http://schemas.microsoft.com/win/2004/08/events/event">
    <System>
      <Provider Name="PowerShell" /> 
      <EventID Qualifiers="0">403</EventID> 
      <Level>4</Level> 
      <Task>4</Task> 
      <Keywords>0x80000000000000</Keywords> 
      <TimeCreated SystemTime="2019-10-25T20:26:35.737437000Z" /> 
      <EventRecordID>353</EventRecordID> 
      <Channel>Windows PowerShell</Channel> 
      <Computer>LAB-PC</Computer> 
      <Security /> 
    </System>
	<EventData>
 	  	<Data>Stopped</Data> 
      	<Data>Available</Data> 
      	<Data>NewEngineState=Stopped PreviousEngineState=Available SequenceNumber=15 HostName=ConsoleHost HostVersion=5.1.18362.145 HostId=9acf0149-61aa-419e-9ac2-ef336a40a31a HostApplication=powershell -ep bypass -e JABjAD0ATgBlAHcALQBPAGIAagBlAGMAdAAgAFMAeQBzAHQAZQBtAC4ATgBlAHQALgBXAGUAYgBDAGwAaQBlAG4AdAA7AEkARQBYACAAJABjAC4ARABvAHcAbgBsAG8AYQBkAFMAdAByAGkAbgBnACgAIgBoAHQAdABwADoALwAvADEAMgA3AC4AMAAuADAALgAxADoAOAAwADAAMAAvAHMAIgApAA== EngineVersion=5.1.18362.145 RunspaceId=c5d60be5-441d-408a-9e17-36084284756d PipelineId= CommandName= CommandType= ScriptName= CommandPath= CommandLine=</Data> 
	</EventData>
</Event>
```

Rhaegal parses all the data from the event. Here how you can reference a field:

* If the field is a `text` like the `EventID` then basically the key is `EventID` unless there is an attribute called `Name` then you would use `<TAG_NAME>.<NAME_ATTRIBUTE_VALUE>`
* If the field is an attribute then you can reference it using `<TAG_NAME>.<ATTRIBUTE_NAME>`. for example if you want to reference the `SystemTime` attribute in the `TimeCreated` tag then you would use `TimeCreated.SystemTime`
* Finally if you want to reference a field that repeats multiple times such as the `Data` tag inside `EventData` section you would use `Data0` for the first child, `Data1` for the second and so on
Welcome to the com.castsoftware.uc.msmq.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `input methods` for MSMQ, which is not yet covered by the standard configuration.

<a name="situation"></a>
# In what situation should you install this extension?    
* When your .NET application uses MSQM to acquire data (receive messages), and you want to enable User input check Data flow analyzer with accurate results, especially considering data comming from MSMQ queues as tainted input.       
Since AIP 8.3.XX

How can one notice such a configuration is required ?     
* When the architecture review revealed that the application acquire data from an MSMQ queue.    
* When some System.Messaging methods are listed in the SecurityAnalyzer.log after the message :    
**`2019-06-12 23:05:34,945 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets Method without neither implementation nor definition:`**      
[System.Messaging]System.Messaging.MessageQueue.+ctor([mscorlib]System.String)     
[System.Messaging]System.Messaging.MessageQueue.Receive()     
[System.Messaging]System.Messaging.Message.set_Formatter([System.Messaging]System.Messaging.IMessageFormatter)    
[System.Messaging]System.Messaging.Message.get_Body()    
[System.Messaging]System.Messaging.BinaryMessageFormatter.+ctor()    

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:------------------------ |
| MSMQ                     | System.Messaging.MessageQueue             | not yet                  |


**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| aLibrary                 | aClass                                    | not yet defined         |         

and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.25** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`MessageQueue.dll_2.1.0`** (version will vary) has been loaded correctly as follow:              

2019-06-13 00:44:13,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.msmq.blackboxes\configuration\blackboxes\NET_MSMQ.MessageQueue.blackbox.xml     
2019-06-13 00:44:13,505 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating MessageQueue.dll_2.1.0**     
2019-06-13 00:44:13,674 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.read()     
...    


2) Check that the method `Receive()` is listed in the source methods     :    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.TaintedInputAnalyzer .ctor Start search of flaw sources    
2019-06-13 00:44:14,113 INFO  SecurityAnalyzer.Utils FindInputs Start search of flaw sources    
2019-06-13 00:44:14,115 INFO  CastIL.EntryPointFinder FindInputs Starting search of inputs for [cast#lib]Network.read()    
2019-06-13 00:44:14,357 INFO  CastIL.EntryPointFinder FindInputs Inputs:     
 [cast#lib]Network.read() (373)    
... (approx. 350 predefined methods listed)    
 [System.Web]System.Web.UI.ITextControl.get_Text() (0)                    -- end of input predefined methods    
 **[MessageQueue.dll]System.Messaging.MessageQueue.Receive() (1)**            -- custom definition for Receive() is taken into account. The number (1) indicate the number of calls to this methods in application source code.    
...    

<a name="expect"></a>
# What results can you expect?

Dataflow analysis will be enabled correctly for .NET applications using MSMQ client to read message from a queue.    
As a consequence, you may get flaws found in the log, and violations displayed in the Dashboard, as follow:     
![Sample violation with MSMQ message reading as input](https://github.com/CAST-Extend/com.castsoftware.uc.msmq.blackboxes/blob/master/ED_sample_violation.png?raw=true) 

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- define more methods like ReceiveByCorrelationId(), ReceiveById(), ReceiveByLookupId(), each having several signatures   DONE in 2.3.0   
- define more methods like GetAllMessages(), Peek(), PeekByCorrelationId(), PeekById(), PeekByLookupId(),...   
- Manage the asynchronous receive pattern (to be performed by R&D, with implicit blackbox):   
     - ReceiveCompletedEventHandler
     - BeginReceive   
     - ...

<a name="RNs"></a>
## Release Notes

## Version 2.1.0 Release Notes
* Initial publication
*  Define Receive() as input method for training exercise purpose, for sample application found at [MSMQ Sample apps](https://github.com/vishivish18/MSMQ).    
* It can be used in production, provided Receive() is the method used to acquire data from MSMQ.    

## Version 2.2.0 Release Notes
* Addition of other Receive() methods   
* Move to Network.readAPI in order to align with other queuing APIs (JMS, IBM MQ, ...)   It will require 8.3.25 or above   

## Version 2.3.0 Release Notes
* Addition of other methods: ReceiveByCorrelationId(), ReceiveById(), ReceiveByLookupId()  

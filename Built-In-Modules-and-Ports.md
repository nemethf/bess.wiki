__This text is auto-generated from comments in the module code.  To edit the contents of this page, please edit the comments in `bess/protobuf` in the main BESS repository.__  To see how this page is automatically re-generated after each commit, check out [this repository](https://github.com/nemethf/bess-doc2wiki).
# Protocol Documentation
<a name="top"/>

## Table of Contents

- [bess_msg.proto](#bess_msg.proto)
    - [AddTcRequest](#bess.pb.AddTcRequest)
    - [AddWorkerRequest](#bess.pb.AddWorkerRequest)
    - [CheckSchedulingConstraintsResponse](#bess.pb.CheckSchedulingConstraintsResponse)
    - [CheckSchedulingConstraintsResponse.ViolatingClass](#bess.pb.CheckSchedulingConstraintsResponse.ViolatingClass)
    - [CheckSchedulingConstraintsResponse.ViolatingModule](#bess.pb.CheckSchedulingConstraintsResponse.ViolatingModule)
    - [.Request](#bess.pb..Request)
    - [.Response](#bess.pb..Response)
    - [ConfigureGateHookRequest](#bess.pb.ConfigureGateHookRequest)
    - [ConfigureGateHookResponse](#bess.pb.ConfigureGateHookResponse)
    - [ConfigureResumeHookRequest](#bess.pb.ConfigureResumeHookRequest)
    - [ConnectModulesRequest](#bess.pb.ConnectModulesRequest)
    - [CreateModuleRequest](#bess.pb.CreateModuleRequest)
    - [CreateModuleResponse](#bess.pb.CreateModuleResponse)
    - [CreatePortRequest](#bess.pb.CreatePortRequest)
    - [CreatePortResponse](#bess.pb.CreatePortResponse)
    - [DestroyModuleRequest](#bess.pb.DestroyModuleRequest)
    - [DestroyPortRequest](#bess.pb.DestroyPortRequest)
    - [DestroyWorkerRequest](#bess.pb.DestroyWorkerRequest)
    - [DisconnectModulesRequest](#bess.pb.DisconnectModulesRequest)
    - [DumpMempoolRequest](#bess.pb.DumpMempoolRequest)
    - [DumpMempoolResponse](#bess.pb.DumpMempoolResponse)
    - [EmptyRequest](#bess.pb.EmptyRequest)
    - [EmptyResponse](#bess.pb.EmptyResponse)
    - [GateHook.Request](#bess.pb.GateHook.Request)
    - [GateHookInfo](#bess.pb.GateHookInfo)
    - [GetDriverInfoRequest](#bess.pb.GetDriverInfoRequest)
    - [GetDriverInfoResponse](#bess.pb.GetDriverInfoResponse)
    - [GetGateHookClassInfoRequest](#bess.pb.GetGateHookClassInfoRequest)
    - [GetGateHookClassInfoResponse](#bess.pb.GetGateHookClassInfoResponse)
    - [GetLinkStatusRequest](#bess.pb.GetLinkStatusRequest)
    - [GetLinkStatusResponse](#bess.pb.GetLinkStatusResponse)
    - [GetMclassInfoRequest](#bess.pb.GetMclassInfoRequest)
    - [GetMclassInfoResponse](#bess.pb.GetMclassInfoResponse)
    - [GetModuleInfoRequest](#bess.pb.GetModuleInfoRequest)
    - [GetModuleInfoResponse](#bess.pb.GetModuleInfoResponse)
    - [GetModuleInfoResponse.Attribute](#bess.pb.GetModuleInfoResponse.Attribute)
    - [GetModuleInfoResponse.GateHook](#bess.pb.GetModuleInfoResponse.GateHook)
    - [GetModuleInfoResponse.IGate](#bess.pb.GetModuleInfoResponse.IGate)
    - [GetModuleInfoResponse.OGate](#bess.pb.GetModuleInfoResponse.OGate)
    - [GetPortConfRequest](#bess.pb.GetPortConfRequest)
    - [GetPortConfResponse](#bess.pb.GetPortConfResponse)
    - [GetPortStatsRequest](#bess.pb.GetPortStatsRequest)
    - [GetPortStatsResponse](#bess.pb.GetPortStatsResponse)
    - [GetPortStatsResponse.Stat](#bess.pb.GetPortStatsResponse.Stat)
    - [GetTcStatsRequest](#bess.pb.GetTcStatsRequest)
    - [GetTcStatsResponse](#bess.pb.GetTcStatsResponse)
    - [ImportPluginRequest](#bess.pb.ImportPluginRequest)
    - [ListDriversResponse](#bess.pb.ListDriversResponse)
    - [ListGateHookClassResponse](#bess.pb.ListGateHookClassResponse)
    - [ListGateHooksResponse](#bess.pb.ListGateHooksResponse)
    - [ListMclassResponse](#bess.pb.ListMclassResponse)
    - [ListModulesResponse](#bess.pb.ListModulesResponse)
    - [ListModulesResponse.Module](#bess.pb.ListModulesResponse.Module)
    - [ListPluginsResponse](#bess.pb.ListPluginsResponse)
    - [ListPortsResponse](#bess.pb.ListPortsResponse)
    - [ListPortsResponse.Port](#bess.pb.ListPortsResponse.Port)
    - [ListTcsRequest](#bess.pb.ListTcsRequest)
    - [ListTcsResponse](#bess.pb.ListTcsResponse)
    - [ListTcsResponse.TrafficClassStatus](#bess.pb.ListTcsResponse.TrafficClassStatus)
    - [ListWorkersResponse](#bess.pb.ListWorkersResponse)
    - [ListWorkersResponse.WorkerStatus](#bess.pb.ListWorkersResponse.WorkerStatus)
    - [MempoolDump](#bess.pb.MempoolDump)
    - [PauseWorkerRequest](#bess.pb.PauseWorkerRequest)
    - [Pcapng()](#bess.pb.Pcapng())
    - [PortConf](#bess.pb.PortConf)
    - [ResumeWorkerRequest](#bess.pb.ResumeWorkerRequest)
    - [SetPortConfRequest](#bess.pb.SetPortConfRequest)
    - [Tcpdump()](#bess.pb.Tcpdump())
    - [Track()](#bess.pb.Track())
    - [TrafficClass](#bess.pb.TrafficClass)
    - [TrafficClass.LimitEntry](#bess.pb.TrafficClass.LimitEntry)
    - [TrafficClass.MaxBurstEntry](#bess.pb.TrafficClass.MaxBurstEntry)
    - [UnloadPluginRequest](#bess.pb.UnloadPluginRequest)
    - [UpdateTcParamsRequest](#bess.pb.UpdateTcParamsRequest)
    - [UpdateTcParentRequest](#bess.pb.UpdateTcParentRequest)
    - [VersionResponse](#bess.pb.VersionResponse)
  
  
  
  

- [error.proto](#error.proto)
    - [Error](#bess.pb.Error)
  
  
  
  

- [module_msg.proto](#module_msg.proto)
    - [ACL()](#bess.pb.ACL())
    - [ACL().Rule](#bess.pb.ACL().Rule)
    - [ArpResponder()](#bess.pb.ArpResponder())
    - [BPF()](#bess.pb.BPF())
    - [BPF().Filter](#bess.pb.BPF().Filter)
    - [BPF.Clear()](#bess.pb.BPF.Clear())
    - [Buffer()](#bess.pb.Buffer())
    - [Bypass()](#bess.pb.Bypass())
    - [DRR()](#bess.pb.DRR())
    - [DRRMaxFlowQueueSize()](#bess.pb.DRRMaxFlowQueueSize())
    - [DRRQuantum()](#bess.pb.DRRQuantum())
    - [Dump()](#bess.pb.Dump())
    - [Empty()](#bess.pb.Empty())
    - [EtherEncap()](#bess.pb.EtherEncap())
    - [ExactMatch()](#bess.pb.ExactMatch())
    - [ExactMatch.Add()](#bess.pb.ExactMatch.Add())
    - [ExactMatch.Clear()](#bess.pb.ExactMatch.Clear())
    - [ExactMatch.Delete()](#bess.pb.ExactMatch.Delete())
    - [ExactMatch.SetDefaultGate()](#bess.pb.ExactMatch.SetDefaultGate())
    - [ExactMatchConfig](#bess.pb.ExactMatchConfig)
    - [FlowGen()](#bess.pb.FlowGen())
    - [FlowGen.SetBurst()](#bess.pb.FlowGen.SetBurst())
    - [GenericDecap()](#bess.pb.GenericDecap())
    - [GenericEncap()](#bess.pb.GenericEncap())
    - [GenericEncap().EncapField](#bess.pb.GenericEncap().EncapField)
    - [HashLB()](#bess.pb.HashLB())
    - [HashLB.SetGates()](#bess.pb.HashLB.SetGates())
    - [HashLB.SetMode()](#bess.pb.HashLB.SetMode())
    - [IPEncap()](#bess.pb.IPEncap())
    - [IPLookup()](#bess.pb.IPLookup())
    - [IPLookup.Add()](#bess.pb.IPLookup.Add())
    - [IPLookup.Clear()](#bess.pb.IPLookup.Clear())
    - [IPLookup.Delete()](#bess.pb.IPLookup.Delete())
    - [L2Forward()](#bess.pb.L2Forward())
    - [L2Forward.Add()](#bess.pb.L2Forward.Add())
    - [L2Forward.Add().Entry](#bess.pb.L2Forward.Add().Entry)
    - [L2Forward.Delete()](#bess.pb.L2Forward.Delete())
    - [L2Forward.Lookup()](#bess.pb.L2Forward.Lookup())
    - [L2Forward.LookupResponse](#bess.pb.L2Forward.LookupResponse)
    - [L2Forward.Populate()](#bess.pb.L2Forward.Populate())
    - [L2Forward.SetDefaultGate()](#bess.pb.L2Forward.SetDefaultGate())
    - [MACSwap()](#bess.pb.MACSwap())
    - [Measure()](#bess.pb.Measure())
    - [Measure.GetSummary()](#bess.pb.Measure.GetSummary())
    - [Measure.GetSummaryResponse](#bess.pb.Measure.GetSummaryResponse)
    - [Measure.GetSummaryResponse.Histogram](#bess.pb.Measure.GetSummaryResponse.Histogram)
    - [Merge()](#bess.pb.Merge())
    - [MetadataTest()](#bess.pb.MetadataTest())
    - [MetadataTest().ReadEntry](#bess.pb.MetadataTest().ReadEntry)
    - [MetadataTest().UpdateEntry](#bess.pb.MetadataTest().UpdateEntry)
    - [MetadataTest().WriteEntry](#bess.pb.MetadataTest().WriteEntry)
    - [MplsPop()](#bess.pb.MplsPop())
    - [NAT()](#bess.pb.NAT())
    - [NAT().ExternalAddress](#bess.pb.NAT().ExternalAddress)
    - [NAT().PortRange](#bess.pb.NAT().PortRange)
    - [NoOp()](#bess.pb.NoOp())
    - [PortInc()](#bess.pb.PortInc())
    - [PortInc.SetBurst()](#bess.pb.PortInc.SetBurst())
    - [PortOut()](#bess.pb.PortOut())
    - [Queue()](#bess.pb.Queue())
    - [Queue.GetStatus()](#bess.pb.Queue.GetStatus())
    - [Queue.GetStatusResponse](#bess.pb.Queue.GetStatusResponse)
    - [Queue.SetBurst()](#bess.pb.Queue.SetBurst())
    - [Queue.SetSize()](#bess.pb.Queue.SetSize())
    - [QueueInc()](#bess.pb.QueueInc())
    - [QueueInc.SetBurst()](#bess.pb.QueueInc.SetBurst())
    - [QueueOut()](#bess.pb.QueueOut())
    - [RandomSplit()](#bess.pb.RandomSplit())
    - [RandomSplit.SetDroprate()](#bess.pb.RandomSplit.SetDroprate())
    - [RandomSplit.SetGates()](#bess.pb.RandomSplit.SetGates())
    - [RandomUpdate()](#bess.pb.RandomUpdate())
    - [RandomUpdate().Field](#bess.pb.RandomUpdate().Field)
    - [RandomUpdate.Clear()](#bess.pb.RandomUpdate.Clear())
    - [Replicate()](#bess.pb.Replicate())
    - [Replicate.SetGates()](#bess.pb.Replicate.SetGates())
    - [Rewrite()](#bess.pb.Rewrite())
    - [Rewrite.Clear()](#bess.pb.Rewrite.Clear())
    - [RoundRobin()](#bess.pb.RoundRobin())
    - [RoundRobin.SetGates()](#bess.pb.RoundRobin.SetGates())
    - [RoundRobin.SetMode()](#bess.pb.RoundRobin.SetMode())
    - [SetMetadata()](#bess.pb.SetMetadata())
    - [SetMetadata().Attribute](#bess.pb.SetMetadata().Attribute)
    - [Sink()](#bess.pb.Sink())
    - [Source()](#bess.pb.Source())
    - [Source.SetBurst()](#bess.pb.Source.SetBurst())
    - [Source.SetPktSize()](#bess.pb.Source.SetPktSize())
    - [Split()](#bess.pb.Split())
    - [StaticNAT()](#bess.pb.StaticNAT())
    - [StaticNAT().AddressRange](#bess.pb.StaticNAT().AddressRange)
    - [StaticNAT().AddressRangePair](#bess.pb.StaticNAT().AddressRangePair)
    - [Timestamp()](#bess.pb.Timestamp())
    - [Update()](#bess.pb.Update())
    - [Update().Field](#bess.pb.Update().Field)
    - [Update.Clear()](#bess.pb.Update.Clear())
    - [UrlFilter()](#bess.pb.UrlFilter())
    - [UrlFilter().Url](#bess.pb.UrlFilter().Url)
    - [UrlFilterConfig](#bess.pb.UrlFilterConfig)
    - [VLANPop()](#bess.pb.VLANPop())
    - [VLANPush()](#bess.pb.VLANPush())
    - [VLANSplit()](#bess.pb.VLANSplit())
    - [VXLANDecap()](#bess.pb.VXLANDecap())
    - [VXLANEncap()](#bess.pb.VXLANEncap())
    - [WildcardMatch()](#bess.pb.WildcardMatch())
    - [WildcardMatch.Add()](#bess.pb.WildcardMatch.Add())
    - [WildcardMatch.Clear()](#bess.pb.WildcardMatch.Clear())
    - [WildcardMatch.Delete()](#bess.pb.WildcardMatch.Delete())
    - [WildcardMatch.SetDefaultGate()](#bess.pb.WildcardMatch.SetDefaultGate())
    - [WildcardMatchConfig](#bess.pb.WildcardMatchConfig)
    - [WorkerSplit()](#bess.pb.WorkerSplit())
    - [WorkerSplit().WorkerGatesEntry](#bess.pb.WorkerSplit().WorkerGatesEntry)
  
  
  
  

- [service.proto](#service.proto)
  
  
  
    - [BESSControl](#bess.pb.BESSControl)
  

- [util_msg.proto](#util_msg.proto)
    - [Field](#bess.pb.Field)
    - [FieldData](#bess.pb.FieldData)
  
  
  
  

- [Scalar Value Types](#scalar-value-types)



<a name="bess_msg.proto"/>
<p align="right"><a href="#top">Top</a></p>

## bess_msg.proto



<a name="bess.pb.AddTcRequest"/>

### AddTcRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class | [TrafficClass](#bess.pb.TrafficClass) |  |  |






<a name="bess.pb.AddWorkerRequest"/>

### AddWorkerRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | Worker ID to be added |
| core | [int64](#int64) |  | CPU core ID on which the worker would run |
| scheduler | [string](#string) |  | Empty string denotes default scheduler. |






<a name="bess.pb.CheckSchedulingConstraintsResponse"/>

### CheckSchedulingConstraintsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| fatal | [bool](#bool) |  |  |
| violations | [CheckSchedulingConstraintsResponse.ViolatingClass](#bess.pb.CheckSchedulingConstraintsResponse.ViolatingClass) | repeated |  |
| modules | [CheckSchedulingConstraintsResponse.ViolatingModule](#bess.pb.CheckSchedulingConstraintsResponse.ViolatingModule) | repeated |  |






<a name="bess.pb.CheckSchedulingConstraintsResponse.ViolatingClass"/>

### CheckSchedulingConstraintsResponse.ViolatingClass



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |
| constraint | [int32](#int32) |  |  |
| assigned_node | [int32](#int32) |  |  |
| assigned_core | [int32](#int32) |  |  |






<a name="bess.pb.CheckSchedulingConstraintsResponse.ViolatingModule"/>

### CheckSchedulingConstraintsResponse.ViolatingModule



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  |  |






<a name="bess.pb..Request"/>

### .Request



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of module/port/driver |
| cmd | [string](#string) |  | Name of command |
| arg | [google.protobuf.Any](#google.protobuf.Any) |  | . argument |






<a name="bess.pb..Response"/>

### .Response



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| data | [google.protobuf.Any](#google.protobuf.Any) |  | . response (see *_msg.proto) |






<a name="bess.pb.ConfigureGateHookRequest"/>

### ConfigureGateHookRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hook | [GateHookInfo](#bess.pb.GateHookInfo) |  |  |
| enable | [bool](#bool) |  |  |






<a name="bess.pb.ConfigureGateHookResponse"/>

### ConfigureGateHookResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of the created gatehook (specified or default one) |






<a name="bess.pb.ConfigureResumeHookRequest"/>

### ConfigureResumeHookRequest
Enable/Disable a global ResumeHook.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hook_name | [string](#string) |  | Name of the hook |
| enable | [bool](#bool) |  | Installs the hook if True, else uninstalls |
| arg | [google.protobuf.Any](#google.protobuf.Any) |  | Hook-specific arguments |






<a name="bess.pb.ConnectModulesRequest"/>

### ConnectModulesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| m1 | [string](#string) |  | Name of &#34;previous&#34; module name |
| m2 | [string](#string) |  | name of &#34;next&#34; module name |
| ogate | [uint64](#uint64) |  | m1&#39;s output gate ID |
| igate | [uint64](#uint64) |  | m2&#39;s input gate ID |
| skip_default_hooks | [bool](#bool) |  | If true do not attach default hooks at the input/output gate. / (Currently, the only default hook is the &#34;Track&#34; hook at the ogate) |






<a name="bess.pb.CreateModuleRequest"/>

### CreateModuleRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of the module to create. Every module must have a unique name. / If not specified, a default name will be assigned / (returned via CreateModuleResponse for future reference). |
| mclass | [string](#string) |  | Name of module type. Must be specified. |
| arg | [google.protobuf.Any](#google.protobuf.Any) |  | Protobuf message to be used for module initialization. / See module_msg.proto for the argument message types. |






<a name="bess.pb.CreateModuleResponse"/>

### CreateModuleResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of the created module (specified or default one) |






<a name="bess.pb.CreatePortRequest"/>

### CreatePortRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of the port to create. Every port must have a unique name. / If not specified, a default name will be assigned / (returned via CreatePortResponse for future reference). |
| driver | [string](#string) |  | Name of port driver. Must be specified. |
| num_inc_q | [uint64](#uint64) |  | Number of incoming/RX queues (Ext -&gt; BESS). Default is 1 |
| num_out_q | [uint64](#uint64) |  | Number of outgoind/TX queues (BESS -&gt; Ext). Default is 1 |
| size_inc_q | [uint64](#uint64) |  | Size of each incoming queue (# of packets). / If not set (0), a driver-specific default value will be used. |
| size_out_q | [uint64](#uint64) |  | Size of each incoming queue (# of packets). / If not set (0), a driver-specific default value will be used. |
| arg | [google.protobuf.Any](#google.protobuf.Any) |  | Driver specific argument for port initialization. See port_msg.proto |






<a name="bess.pb.CreatePortResponse"/>

### CreatePortResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of the created port (specified or default one) |
| mac_addr | [string](#string) |  | Port MAC address (specified or default one) |






<a name="bess.pb.DestroyModuleRequest"/>

### DestroyModuleRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of module to remove |






<a name="bess.pb.DestroyPortRequest"/>

### DestroyPortRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of port |






<a name="bess.pb.DestroyWorkerRequest"/>

### DestroyWorkerRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | Worker ID |






<a name="bess.pb.DisconnectModulesRequest"/>

### DisconnectModulesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of previous module |
| ogate | [uint64](#uint64) |  | Output gate ID of previous module |






<a name="bess.pb.DumpMempoolRequest"/>

### DumpMempoolRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| socket | [int32](#int32) |  | ID of the socket whose mempool should be dumped. -1 for all sockets |






<a name="bess.pb.DumpMempoolResponse"/>

### DumpMempoolResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| dumps | [MempoolDump](#bess.pb.MempoolDump) | repeated | The list of requested mempool dumps |






<a name="bess.pb.EmptyRequest"/>

### EmptyRequest







<a name="bess.pb.EmptyResponse"/>

### EmptyResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  | Contains a non-zero error code and a non-empty message if and only if / there has been an error |






<a name="bess.pb.GateHook.Request"/>

### GateHook.Request



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| hook | [GateHookInfo](#bess.pb.GateHookInfo) |  | N.B.: this includes the command argument |
| cmd | [string](#string) |  |  |






<a name="bess.pb.GateHookInfo"/>

### GateHookInfo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class_name | [string](#string) |  | Name of the hook class |
| hook_name | [string](#string) |  | Name of the hook |
| module_name | [string](#string) |  | Name of module |
| igate | [int64](#int64) |  | Input gate index. All input gates if -1 |
| ogate | [int64](#int64) |  | Output gate index. All output gates if -1 |
| arg | [google.protobuf.Any](#google.protobuf.Any) |  | Hook-specific arguments |






<a name="bess.pb.GetDriverInfoRequest"/>

### GetDriverInfoRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| driver_name | [string](#string) |  | Name of port driver |






<a name="bess.pb.GetDriverInfoResponse"/>

### GetDriverInfoResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of port driver |
| help | [string](#string) |  | 1-line description of the driver |
| commands | [string](#string) | repeated | List of supported commands (TODO) |






<a name="bess.pb.GetGateHookClassInfoRequest"/>

### GetGateHookClassInfoRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of gatehook type |






<a name="bess.pb.GetGateHookClassInfoResponse"/>

### GetGateHookClassInfoResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of gatehook type |
| help | [string](#string) |  | 1=line description of the gatehook type |
| cmds | [string](#string) | repeated | List of commands supported by the gatehook |
| cmd_args | [string](#string) | repeated | Corresponding Protobuf message types |






<a name="bess.pb.GetLinkStatusRequest"/>

### GetLinkStatusRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | name of the port to query |






<a name="bess.pb.GetLinkStatusResponse"/>

### GetLinkStatusResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| speed | [uint32](#uint32) |  | speed in mbps: 1000, 40000, etc. 0 for vports |
| full_duplex | [bool](#bool) |  | full-duplex enabled? |
| autoneg | [bool](#bool) |  | auto-negotiated speed and duplex? |
| link_up | [bool](#bool) |  | link up? |






<a name="bess.pb.GetMclassInfoRequest"/>

### GetMclassInfoRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of module type |






<a name="bess.pb.GetMclassInfoResponse"/>

### GetMclassInfoResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of module type |
| help | [string](#string) |  | 1=line description of the module type |
| cmds | [string](#string) | repeated | List of commands supported by the module |
| cmd_args | [string](#string) | repeated | Corresponding Protobuf message types |






<a name="bess.pb.GetModuleInfoRequest"/>

### GetModuleInfoRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of module to query |






<a name="bess.pb.GetModuleInfoResponse"/>

### GetModuleInfoResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| name | [string](#string) |  | Name of module |
| mclass | [string](#string) |  | Module type |
| desc | [string](#string) |  | Current status of module as a short, 1-line string |
| igates | [GetModuleInfoResponse.IGate](#bess.pb.GetModuleInfoResponse.IGate) | repeated | List of connected input gates |
| ogates | [GetModuleInfoResponse.OGate](#bess.pb.GetModuleInfoResponse.OGate) | repeated | List of connected output gates |
| metadata | [GetModuleInfoResponse.Attribute](#bess.pb.GetModuleInfoResponse.Attribute) | repeated | List of metadata used by the module |
| deadends | [uint64](#uint64) |  | Number of packets deadended or explicitly dropped by this module |






<a name="bess.pb.GetModuleInfoResponse.Attribute"/>

### GetModuleInfoResponse.Attribute



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of per-packet metadata attribute |
| size | [uint64](#uint64) |  | Size of attribute (in bytes) |
| mode | [string](#string) |  | &#34;read&#34;, &#34;write&#34;, or &#34;update&#34; |
| offset | [int64](#int64) |  | (internal debugging purpose only) |






<a name="bess.pb.GetModuleInfoResponse.GateHook"/>

### GetModuleInfoResponse.GateHook



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class_name | [string](#string) |  | gate hook class_name and |
| hook_name | [string](#string) |  | gate hook name |






<a name="bess.pb.GetModuleInfoResponse.IGate"/>

### GetModuleInfoResponse.IGate



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| igate | [uint64](#uint64) |  | Input gate ID |
| ogates | [GetModuleInfoResponse.IGate.OGate](#bess.pb.GetModuleInfoResponse.IGate.OGate) | repeated | The list of upstream output gates |
| cnt | [uint64](#uint64) |  | # of packet batches seen |
| pkts | [uint64](#uint64) |  | # of packets seen |
| bytes | [uint64](#uint64) |  | # of bytes seen |
| timestamp | [double](#double) |  | The time that cnt/pkts counters were read |
| gatehooks | [GetModuleInfoResponse.GateHook](#bess.pb.GetModuleInfoResponse.GateHook) | repeated | List of gate hook |






<a name="bess.pb.GetModuleInfoResponse.OGate"/>

### GetModuleInfoResponse.OGate



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ogate | [uint64](#uint64) |  | Output gate ID |
| cnt | [uint64](#uint64) |  | # of packet batches seen |
| pkts | [uint64](#uint64) |  | # of packets seen |
| bytes | [uint64](#uint64) |  | # of bytes seen |
| timestamp | [double](#double) |  | The time thatcnt/pkts counters were read |
| name | [string](#string) |  | Name of the &#34;next&#34; module it connects to |
| igate | [uint64](#uint64) |  | Input gate ID of the &#34;next&#34; module |
| gatehooks | [GetModuleInfoResponse.GateHook](#bess.pb.GetModuleInfoResponse.GateHook) | repeated | List of gate hook |






<a name="bess.pb.GetPortConfRequest"/>

### GetPortConfRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of port |






<a name="bess.pb.GetPortConfResponse"/>

### GetPortConfResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| conf | [PortConf](#bess.pb.PortConf) |  |  |






<a name="bess.pb.GetPortStatsRequest"/>

### GetPortStatsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of port |






<a name="bess.pb.GetPortStatsResponse"/>

### GetPortStatsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| inc | [GetPortStatsResponse.Stat](#bess.pb.GetPortStatsResponse.Stat) |  | Port stats for incoming (Ext -&gt; BESS) direction. |
| out | [GetPortStatsResponse.Stat](#bess.pb.GetPortStatsResponse.Stat) |  | Port stats for outgoing (BESS -&gt; Ext) direction. |
| timestamp | [double](#double) |  | Time that stat counters were read. |






<a name="bess.pb.GetPortStatsResponse.Stat"/>

### GetPortStatsResponse.Stat



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| packets | [uint64](#uint64) |  | Number of objects that have been successfully sent/received. / All counters shows the accumulated value since port initialization. |
| dropped | [uint64](#uint64) |  | Number of dropped packets. / For incoming direction, it implies BESS is not picking up fast enough. / For outgoing direction, non-zero drop counter indicates that the &#34;peer&#34; / of this port is the performance bottleneck: namely, VMs/containers/apps / for virtual ports, or PCIe/NIC/link for physical port. |
| bytes | [uint64](#uint64) |  | Total number of bytes, not including Frame CRC or Ethernet overheads |
| requested_hist | [uint64](#uint64) | repeated | Histogram of how many times a given number of packets in a batch was requested. |
| actual_hist | [uint64](#uint64) | repeated | Histogram of how many times a given number of packets in a batch were actually processed. |
| diff_hist | [uint64](#uint64) | repeated | Histogram of the difference between the requested batch size and the actual number of packets processed in that batch. |






<a name="bess.pb.GetTcStatsRequest"/>

### GetTcStatsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of TC |






<a name="bess.pb.GetTcStatsResponse"/>

### GetTcStatsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| timestamp | [double](#double) |  | The time that stat counters were read |
| count | [uint64](#uint64) |  | THe following counters represent the total amount of accumulated resource / usage of a module since its creation.

/ # of scheduled times |
| cycles | [uint64](#uint64) |  | CPU cycles |
| packets | [uint64](#uint64) |  | # of packets |
| bits | [uint64](#uint64) |  | # of bits |






<a name="bess.pb.ImportPluginRequest"/>

### ImportPluginRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| path | [string](#string) |  | Path to the module library (*.so file) |






<a name="bess.pb.ListDriversResponse"/>

### ListDriversResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| driver_names | [string](#string) | repeated | List of availabe port drivers |






<a name="bess.pb.ListGateHookClassResponse"/>

### ListGateHookClassResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| names | [string](#string) | repeated | List of gatehook types |






<a name="bess.pb.ListGateHooksResponse"/>

### ListGateHooksResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| hooks | [GateHookInfo](#bess.pb.GateHookInfo) | repeated |  |






<a name="bess.pb.ListMclassResponse"/>

### ListMclassResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| names | [string](#string) | repeated | List of module types |






<a name="bess.pb.ListModulesResponse"/>

### ListModulesResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| modules | [ListModulesResponse.Module](#bess.pb.ListModulesResponse.Module) | repeated | List of all existing modules |






<a name="bess.pb.ListModulesResponse.Module"/>

### ListModulesResponse.Module



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of module |
| mclass | [string](#string) |  | Module type |
| desc | [string](#string) |  | Current status of module as a short, 1-line string |






<a name="bess.pb.ListPluginsResponse"/>

### ListPluginsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| paths | [string](#string) | repeated | Paths to the module library (*.so file) |






<a name="bess.pb.ListPortsResponse"/>

### ListPortsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| ports | [ListPortsResponse.Port](#bess.pb.ListPortsResponse.Port) | repeated | List of all existing ports |






<a name="bess.pb.ListPortsResponse.Port"/>

### ListPortsResponse.Port



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of port |
| driver | [string](#string) |  | Name of port driver. |
| mac_addr | [string](#string) |  | MAC address of the port |
| num_inc_q | [uint64](#uint64) |  | Number of incoming/RX queues (Ext -&gt; BESS). |
| num_out_q | [uint64](#uint64) |  | Number of outgoind/TX queues (BESS -&gt; Ext). |
| size_inc_q | [uint64](#uint64) |  | Size of each incoming queue (# of packets). |
| size_out_q | [uint64](#uint64) |  | Size of each incoming queue (# of packets). |
| driver_arg | [google.protobuf.Any](#google.protobuf.Any) |  | Driver specific argument that was used for port initialization. See port_msg.proto |






<a name="bess.pb.ListTcsRequest"/>

### ListTcsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | Specify a worker thread to fetch traffic classes. / To include all traffic classes on every worker, specify -1. |






<a name="bess.pb.ListTcsResponse"/>

### ListTcsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| classes_status | [ListTcsResponse.TrafficClassStatus](#bess.pb.ListTcsResponse.TrafficClassStatus) | repeated |  |






<a name="bess.pb.ListTcsResponse.TrafficClassStatus"/>

### ListTcsResponse.TrafficClassStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class | [TrafficClass](#bess.pb.TrafficClass) |  |  |
| parent | [string](#string) |  | Name of its parent TC |






<a name="bess.pb.ListWorkersResponse"/>

### ListWorkersResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| workers_status | [ListWorkersResponse.WorkerStatus](#bess.pb.ListWorkersResponse.WorkerStatus) | repeated | List of all existing workers |






<a name="bess.pb.ListWorkersResponse.WorkerStatus"/>

### ListWorkersResponse.WorkerStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | Worker ID, starting from 0 |
| core | [int64](#int64) |  | CPU core ID on which the worker is pinned |
| running | [bool](#bool) |  | True if running, otherwise False. |
| num_tcs | [int64](#int64) |  | Number of traffic classes running on the worker |
| silent_drops | [int64](#int64) |  | Total number of packets that have been silently dropped on the worker. / Silent drops happen when a module transmit packets via disconnected / output gates. |






<a name="bess.pb.MempoolDump"/>

### MempoolDump



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| socket | [int32](#int32) |  | The socket this mempool belongs to |
| initialized | [bool](#bool) |  | True when this mempool has been initialized |
| mp_size | [uint32](#uint32) |  | The maximum size of this mempool |
| mp_cache_size | [uint32](#uint32) |  | Size of per-lcore default local cache. |
| mp_element_size | [uint32](#uint32) |  | Size of one element |
| mp_populated_size | [uint32](#uint32) |  | Number of populated objects |
| mp_available_count | [uint32](#uint32) |  | Number of entries in this mempool |
| mp_in_use_count | [uint32](#uint32) |  | Number of elements which have been allocated from this mempool |
| ring_count | [uint32](#uint32) |  | Number of entries in the backing ring |
| ring_free_count | [uint32](#uint32) |  | Number of free entries in the backing ring |
| ring_bytes | [uint64](#uint64) |  | Size of the backing ring in bytes |






<a name="bess.pb.PauseWorkerRequest"/>

### PauseWorkerRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | ID of the worker to be paused |






<a name="bess.pb.Pcapng()"/>

### Pcapng()
Enable/Disable pcapng tapping at an input/output gate.
/
/ Once the tap is installed, all packets going through the gate will be
/ captured and sent in pcapng format to the specified named pipe (FIFO).
/ Unlike the Tcpdump hook, this also dumps a textual metadata representation,
/ in the form of a comment to the Enhanced Packet Block. Thus you can run
/ `tcpdump -r &lt;path to FIFO&gt;` or save the stream in a file.
/ This feature may affect performance.
/
/ NOTE: There should be no running worker to run this command.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fifo | [string](#string) |  | Path to the FIFO file. |
| defer | [bool](#bool) |  | If set, we&#39;ll defer opening the FIFO. |
| reconnect | [bool](#bool) |  | If set, we&#39;ll reconnect after failure. |






<a name="bess.pb.PortConf"/>

### PortConf
All configuration parameters updatable at runtime


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mac_addr | [string](#string) |  | MAC address for the new port. Should be &#34;xx:xx:xx:xx:xx:xx&#34; format. / Set to &#39;00:00:00:00:00:00&#39; to use the default/current MAC address |
| mtu | [uint32](#uint32) |  | Port MTU. Set to 0 to accept the default port MTU |
| admin_up | [bool](#bool) |  | Enable or disable the port. / Both admin and link (operational) states must be up to function |






<a name="bess.pb.ResumeWorkerRequest"/>

### ResumeWorkerRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| wid | [int64](#int64) |  | ID of the worker to be resumed |






<a name="bess.pb.SetPortConfRequest"/>

### SetPortConfRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | Name of port |
| conf | [PortConf](#bess.pb.PortConf) |  |  |






<a name="bess.pb.Tcpdump()"/>

### Tcpdump()
Enable/Disable tcpdump tapping at an input/output gate.
/
/ Once the tap is installed, all packets going through the gate will be
/ captured and sent in PCAP format to the specified named pipe (FIFO).
/ Thus you can run `tcpdump -r &lt;path to FIFO&gt;` or save the stream in a file.
/ This feature may affect performance.
/
/ NOTE: There should be no running worker to run this command.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fifo | [string](#string) |  | Path to the FIFO file. |
| defer | [bool](#bool) |  | If set, we&#39;ll defer opening the FIFO. |
| reconnect | [bool](#bool) |  | If set, we&#39;ll reconnect after failure. |






<a name="bess.pb.Track()"/>

### Track()
Enable/Disable the &#34;Track&#34; hook on a gate (or all gates)
/
/ &#34;Track&#34; hook accumulates the number of total packets, batches and bits
/  passing through a gate. This incurs some amount of CPU overheads. While
/  the cost is very small, remember that the delay adds up at every gate.
/
/ NOTE: There should be no running worker to run this command.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| bits | [bool](#bool) |  | Tracks bits too if True, else only packets and batches |






<a name="bess.pb.TrafficClass"/>

### TrafficClass



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| parent | [string](#string) |  | Name of parent TC |
| name | [string](#string) |  | Name of TC |
| blocked | [bool](#bool) |  | Is it running or ready to run at the moment? |
| policy | [string](#string) |  | One of &#34;priority&#34;, &#34;weighted_fair&#34;, &#34;round_robin&#34;, &#34;rate_limit&#34;, &#34;leaf&#34; |
| resource | [string](#string) |  | Type of resource to regulate. Only used for traffic classes of / weighted_fair and rate_limit types. / Should be one of resource types: &#34;count&#34;, &#34;cycle&#34;, &#34;packet&#34;, &#34;bit&#34; |
| priority | [int64](#int64) |  | Used by &#34;priority&#34;. Lower number == high priority. FIXME: should be higher number == higher priority, to be consistent other uses of &#34;priority&#34; in BESS |
| share | [int64](#int64) |  | Relative weight (share), used by &#34;weighted_fair&#34;. / 1 &lt;= share &lt;= 1024 is recommended. Higher number will result in / lower scheduling accuracy. |
| wid | [int64](#int64) |  | Worker ID that this TC belongs to. If -1, the TC will be assigned / to an arbitrary worker. |
| limit | [TrafficClass.LimitEntry](#bess.pb.TrafficClass.LimitEntry) | repeated | Long-term average of resource limit, in cycles/s, packets/s, ... |
| max_burst | [TrafficClass.MaxBurstEntry](#bess.pb.TrafficClass.MaxBurstEntry) | repeated | Burst allowance of resource limit, in cycles, packets, bits, ... / If set to 0, no extra tokens will be saved. |
| leaf_module_name | [string](#string) |  | Only for &#34;leaf&#34;: the task executed by this class. |
| leaf_module_taskid | [uint64](#uint64) |  |  |






<a name="bess.pb.TrafficClass.LimitEntry"/>

### TrafficClass.LimitEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="bess.pb.TrafficClass.MaxBurstEntry"/>

### TrafficClass.MaxBurstEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="bess.pb.UnloadPluginRequest"/>

### UnloadPluginRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| path | [string](#string) |  | Path to the module library (*.so file) |






<a name="bess.pb.UpdateTcParamsRequest"/>

### UpdateTcParamsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class | [TrafficClass](#bess.pb.TrafficClass) |  |  |






<a name="bess.pb.UpdateTcParentRequest"/>

### UpdateTcParentRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class | [TrafficClass](#bess.pb.TrafficClass) |  |  |






<a name="bess.pb.VersionResponse"/>

### VersionResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Error](#bess.pb.Error) |  |  |
| version | [string](#string) |  | Version of bessd |





 

 

 

 



<a name="error.proto"/>
<p align="right"><a href="#top">Top</a></p>

## error.proto



<a name="bess.pb.Error"/>

### Error



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code | [int32](#int32) |  | 0 for success, errno (&gt;0) for failure |
| errmsg | [string](#string) |  |  |





 

 

 

 



<a name="module_msg.proto"/>
<p align="right"><a href="#top">Top</a></p>

## module_msg.proto



<a name="bess.pb.ACL()"/>

### ACL()
The module ACL creates an access control module which by default blocks all traffic, unless it contains a rule which specifies otherwise.
Examples of ACL can be found in [acl.bess](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/acl.bess)

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| rules | [ACL().Rule](#bess.pb.ACL().Rule) | repeated | A list of ACL rules. |






<a name="bess.pb.ACL().Rule"/>

### ACL().Rule
One ACL rule is represented by the following 6-tuple.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| src_ip | [string](#string) |  | Source IP block in CIDR. Wildcard if &#34;&#34;. |
| dst_ip | [string](#string) |  | Destination IP block in CIDR. Wildcard if &#34;&#34;. |
| src_port | [uint32](#uint32) |  | TCP/UDP source port. Wildcard if 0. |
| dst_port | [uint32](#uint32) |  | TCP/UDP Destination port. Wildcard if 0. |
| established | [bool](#bool) |  | Not implemented |
| drop | [bool](#bool) |  | Drop matched packets if true, forward if false. By default ACL drops all traffic. |






<a name="bess.pb.ArpResponder()"/>

### ArpResponder()
The ARP Responder module is responding to ARP requests
TODO: Dynamic learn new MAC&#39;s-IP&#39;s mapping

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ip | [string](#string) |  | One ARP IP-MAC mapping

The IP |
| mac_addr | [string](#string) |  | The MAC address |






<a name="bess.pb.BPF()"/>

### BPF()
The BPF module is an access control module that sends packets out on a particular gate based on whether they match a BPF filter.

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| filters | [BPF().Filter](#bess.pb.BPF().Filter) | repeated | The BPF initialized function takes a list of BPF filters. |






<a name="bess.pb.BPF().Filter"/>

### BPF().Filter
One BPF filter is represented by the following 3-tuple.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| priority | [int64](#int64) |  | The priority level for this rule. If a packet matches multiple rules, it will be forwarded out the gate with the highest priority. If a packet matches multiple rules with the same priority, the behavior is undefined. |
| filter | [string](#string) |  | The actual BPF string. |
| gate | [int64](#int64) |  | What gate to forward packets that match this BPF to. |






<a name="bess.pb.BPF.Clear()"/>

### BPF.Clear()
The BPF module has a command `clear()` that takes no parameters.
This command removes all filters from the module.






<a name="bess.pb.Buffer()"/>

### Buffer()
The Buffer module takes no parameters to initialize (ie, `Buffer()` is sufficient to create one).
Buffer accepts packets and stores them; it may forward them to the next module only after it has
received enough packets to fill an entire PacketBatch.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.Bypass()"/>

### Bypass()
The Bypass module forwards packets by emulating pre-defined packet processing overhead.
It burns cpu cycles per_batch, per_packet, and per-bytes.
Bypass is useful primarily for testing and performance evaluation.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| cycles_per_batch | [uint32](#uint32) |  |  |
| cycles_per_packet | [uint32](#uint32) |  |  |
| cycles_per_byte | [uint32](#uint32) |  |  |






<a name="bess.pb.DRR()"/>

### DRR()
The Module DRR provides fair scheduling of flows based on a quantum which is
number of bytes allocated to each flow on each round of going through all flows.
Examples can be found [./bessctl/conf/samples/drr.bess]

__Input_Gates__: 1
__Output_Gates__:  1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| num_flows | [uint32](#uint32) |  | Number of flows to handle in module |
| quantum | [uint64](#uint64) |  | the number of bytes to allocate to each on every round |
| max_flow_queue_size | [uint32](#uint32) |  | the max size that any Flows queue can get |






<a name="bess.pb.DRRMaxFlowQueueSize()"/>

### DRRMaxFlowQueueSize()
The SetMaxQueueSize function sets a new maximum flow queue size for DRR module.
If the flow&#39;s queue gets to this size, the module starts dropping packets to
that flow until the queue is below this size.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| max_queue_size | [uint32](#uint32) |  | the max size that any Flows queue can get |






<a name="bess.pb.DRRQuantum()"/>

### DRRQuantum()
the SetQuantumSize function sets a new quantum for DRR module to operate on.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| quantum | [uint32](#uint32) |  | the number of bytes to allocate to each on every round |






<a name="bess.pb.Dump()"/>

### Dump()
The Dump module blindly forwards packets without modifying them. It periodically samples a packet and prints out out to the BESS log (by default stored in `/tmp/bessd.INFO`).

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| interval | [double](#double) |  | How frequently to sample and print a packet, in seconds. |






<a name="bess.pb.Empty()"/>

### Empty()







<a name="bess.pb.EtherEncap()"/>

### EtherEncap()
The EtherEncap module wraps packets in an Ethernet header, but it takes no parameters. Instead, Ethernet source, destination, and type are pulled from a packet&#39;s metadata attributes.
For example: `SetMetadata(&#39;dst_mac&#39;, 11:22:33:44:55) -&gt; EtherEncap()`
This is useful when upstream modules wish to assign a MAC address to a packet, e.g., due to an ARP request.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.ExactMatch()"/>

### ExactMatch()
The ExactMatch module splits packets along output gates according to exact match values in arbitrary packet fields.
To instantiate an ExactMatch module, you must specify which fields in the packet to match over. You can add rules using the function `ExactMatch.add(...)`
Fields may be stored either in the packet data or its metadata attributes.
An example script using the ExactMatch code is found
in [`bess/bessctl/conf/samples/exactmatch.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/exactmatch.bess).

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [Field](#bess.pb.Field) | repeated | A list of ExactMatch Fields |
| masks | [FieldData](#bess.pb.FieldData) | repeated | mask(i) corresponds to the mask for field(i) |






<a name="bess.pb.ExactMatch.Add()"/>

### ExactMatch.Add()
The ExactMatch module has a command `add(...)` that takes two parameters.
The ExactMatch initializer specifies what fields in a packet to inspect; add() specifies
which values to check for over these fields.
add() inserts a new rule into the ExactMatch module such that traffic matching
that bytestring will be forwarded
out a specified gate.
Example use: `add(fields=[aton(&#39;12.3.4.5&#39;), aton(&#39;5.4.3.2&#39;)], gate=2)`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) |  | The gate to forward out packets that mach this rule. |
| fields | [FieldData](#bess.pb.FieldData) | repeated | The exact match values to check for |






<a name="bess.pb.ExactMatch.Clear()"/>

### ExactMatch.Clear()
The ExactMatch module has a command `clear()` which takes no parameters.
This command removes all rules from the ExactMatch module.






<a name="bess.pb.ExactMatch.Delete()"/>

### ExactMatch.Delete()
The ExactMatch module has a command `delete(...)` which deletes an existing rule.
Example use: `delete(fields=[aton(&#39;12.3.4.5&#39;), aton(&#39;5.4.3.2&#39;)])`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [FieldData](#bess.pb.FieldData) | repeated | The field values for the rule to be deleted. |






<a name="bess.pb.ExactMatch.SetDefaultGate()"/>

### ExactMatch.SetDefaultGate()
The ExactMatch module has a command `set_default_gate(...)` which takes one parameter.
This command routes all traffic which does _not_ match a rule to a specified gate.
Example use in bessctl: `setDefaultGate(gate=2)`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) |  | The gate number to send the default traffic out. |






<a name="bess.pb.ExactMatchConfig"/>

### ExactMatchConfig
ExactMatchConfig represents the current runtime configuration
of an ExactMatch module, as returned by get_runtime_config and
set by set_runtime_config.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| default_gate | [uint64](#uint64) |  |  |
| rules | [ExactMatch.Add()](#bess.pb.ExactMatch.Add()) | repeated |  |






<a name="bess.pb.FlowGen()"/>

### FlowGen()
The FlowGen module generates simulated TCP flows of packets with correct SYN/FIN flags and sequence numbers.
This module is useful for testing, e.g., a NAT module or other flow-aware code.
Packets are generated off a base, &#34;template&#34; packet by modifying the IP src/dst and TCP src/dst. By default, only the ports are changed and will be modified by incrementing the template ports by up to 20000 more than the template values.

__Input Gates__: 0
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| template | [bytes](#bytes) |  | The packet &#34;template&#34;. All data packets are derived from this template and contain the same payload. |
| pps | [double](#double) |  | The total number of packets per second to generate. |
| flow_rate | [double](#double) |  | The number of new flows to create every second. flow_rate must be &lt;= pps. |
| flow_duration | [double](#double) |  | The lifetime of a flow in seconds. |
| arrival | [string](#string) |  | The packet arrival distribution -- must be either &#34;uniform&#34; or &#34;exponential&#34; |
| duration | [string](#string) |  | The flow duration distribution -- must be either &#34;uniform&#34; or &#34;pareto&#34; |
| quick_rampup | [bool](#bool) |  | Whether or not to populate the flowgenerator with initial flows (start generating full pps rate immediately) or to wait for new flows to be generated naturally (all flows have a SYN packet). |
| ip_src_range | [uint32](#uint32) |  | When generating new flows, FlowGen modifies the template packet by changing the IP src, incrementing it by at most ip_src_range (e.g., if the base packet is 10.0.0.1 and range is 5, it will generate packets with IPs 10.0.0.1-10.0.0.6). |
| ip_dst_range | [uint32](#uint32) |  | When generating new flows, FlowGen modifies the template packet by changing the IP dst, incrementing it by at most ip_dst_range. |
| port_src_range | [uint32](#uint32) |  | When generating new flows, FlowGen modifies the template packet by changing the TCP port, incrementing it by at most port_src_range. |
| port_dst_range | [uint32](#uint32) |  | When generating new flows, FlowGen modifies the template packet by changing the TCP dst port, incrementing it by at most port_dst_range. |






<a name="bess.pb.FlowGen.SetBurst()"/>

### FlowGen.SetBurst()
The FlowGen module has a command `set_burst(...)` that allows you to specify
the maximum number of packets to be stored in a single PacketBatch released
by the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) |  |  |






<a name="bess.pb.GenericDecap()"/>

### GenericDecap()
The GenericDecap module strips off the first few bytes of data from a packet.

__Input Gates__: 1
__Ouptut Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| bytes | [uint64](#uint64) |  | The number of bytes to strip off. |






<a name="bess.pb.GenericEncap()"/>

### GenericEncap()
The GenericEncap module adds a header to packets passing through it.
Takes a list of fields. Each field is either:

 1. {&#39;size&#39;: X, &#39;value&#39;: Y}          (for constant values)
 2. {&#39;size&#39;: X, &#39;attribute&#39;: Y}      (for metadata attributes)

e.g.: `GenericEncap([{&#39;size&#39;: 4, &#39;value&#39;: 0xdeadbeef},
                     {&#39;size&#39;: 2, &#39;attribute&#39;: &#39;foo&#39;},
                     {&#39;size&#39;: 2, &#39;value&#39;: 0x1234}])`
will prepend a 8-byte header:
   `de ad be ef &lt;xx&gt; &lt;xx&gt; 12 34`
where the 2-byte `&lt;xx&gt; &lt;xx&gt;` comes from the value of metadata attribute `&#39;foo&#39;`
for each packet.
An example script using GenericEncap is in [`bess/bessctl/conf/samples/generic_encap.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/generic_encap.bess).

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [GenericEncap().EncapField](#bess.pb.GenericEncap().EncapField) | repeated |  |






<a name="bess.pb.GenericEncap().EncapField"/>

### GenericEncap().EncapField
An EncapField represents one field in the new packet header.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) |  | The length of the field. |
| attribute | [string](#string) |  | The metadata attribute name to pull the field value from |
| value | [FieldData](#bess.pb.FieldData) |  | Or, the fixed value to insert into the packet. |






<a name="bess.pb.HashLB()"/>

### HashLB()
The HashLB module partitions packets between output gates according to either
a hash over their MAC src/dst (`mode=&#39;l2&#39;`), their IP src/dst (`mode=&#39;l3&#39;`), the full
IP/TCP 5-tuple (`mode=&#39;l4&#39;`), or the N-tuple defined by `fields`.

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers over which to partition packets |
| mode | [string](#string) |  | The mode (`&#39;l2&#39;`, `&#39;l3&#39;`, or `&#39;l4&#39;`) for the hash function. |
| fields | [Field](#bess.pb.Field) | repeated | A list of fields that define a custom tuple. |






<a name="bess.pb.HashLB.SetGates()"/>

### HashLB.SetGates()
The HashLB module has a command `set_gates(...)` which takes one parameter.
This function takes in a list of gate numbers to send hashed traffic out over.
Example use in bessctl: `lb.setGates(gates=[0,1,2,3])`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to load balance traffic over |






<a name="bess.pb.HashLB.SetMode()"/>

### HashLB.SetMode()
The HashLB module has a command `set_mode(...)` which takes two parameters.
The `mode` parameter specifies whether the load balancer will hash over the
src/dest ethernet header (`&#39;l2&#39;`), over the src/dest IP addresses (`&#39;l3&#39;`), or over
the flow 5-tuple (`&#39;l4&#39;`).  Alternatively, if the `fields` parameter is set, the
load balancer will hash over the N-tuple with the specified offsets and
sizes.
Example use in bessctl: `lb.set_mode(&#39;l2&#39;)`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) |  | What fields to hash over, `&#39;l2&#39;`, `&#39;l3&#39;`, and `&#39;l4&#39;` are only valid values. |
| fields | [Field](#bess.pb.Field) | repeated | A list of fields that define a custom tuple. |






<a name="bess.pb.IPEncap()"/>

### IPEncap()
Encapsulates a packet with an IP header, where IP src, dst, and proto are filled in
by metadata values carried with the packet. Metadata attributes must include:
ip_src, ip_dst, ip_proto, ip_nexthop, and ether_type.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.IPLookup()"/>

### IPLookup()
An IPLookup module perfroms LPM lookups over a packet destination.
IPLookup takes no parameters to instantiate.
To add rules to the IPLookup table, use `IPLookup.add()`

__Input Gates__: 1
__Output Gates__: many (configurable, depending on rule values)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| max_rules | [uint32](#uint32) |  | Maximum number of rules (default: 1024) |
| max_tbl8s | [uint32](#uint32) |  | Maximum number of IP prefixes with smaller than /24 (default: 128) |






<a name="bess.pb.IPLookup.Add()"/>

### IPLookup.Add()
The IPLookup module has a command `add(...)` which takes three paramters.
This function accepts the routing rules -- CIDR prefix, CIDR prefix length,
and what gate to forward matching traffic out on.
Example use in bessctl: `table.add(prefix=&#39;10.0.0.0&#39;, prefix_len=8, gate=2)`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| prefix | [string](#string) |  | The CIDR IP part of the prefix to match |
| prefix_len | [uint64](#uint64) |  | The prefix length |
| gate | [uint64](#uint64) |  | The number of the gate to forward matching traffic on. |






<a name="bess.pb.IPLookup.Clear()"/>

### IPLookup.Clear()
The IPLookup module has a command `clear()` which takes no parameters.
This function removes all rules in the IPLookup table.
Example use in bessctl: `myiplookuptable.clear()`






<a name="bess.pb.IPLookup.Delete()"/>

### IPLookup.Delete()
The IPLookup module has a command `delete(...)` which takes two paramters.
This function accepts the routing rules -- CIDR prefix, CIDR prefix length,
Example use in bessctl: `table.delete(prefix=&#39;10.0.0.0&#39;, prefix_len=8)`


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| prefix | [string](#string) |  | The CIDR IP part of the prefix to match |
| prefix_len | [uint64](#uint64) |  | The prefix length |






<a name="bess.pb.L2Forward()"/>

### L2Forward()
An L2Forward module forwards packets to an output gate according to exact-match rules over
an Ethernet destination.
Note that this is _not_ a learning switch -- forwards according to fixed
routes specified by `add(..)`.

__Input Gates__: 1
__Ouput Gates__: many (configurable, depending on rules)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int64](#int64) |  | Configures the forwarding hash table -- total number of hash table entries. |
| bucket | [int64](#int64) |  | Configures the forwarding hash table -- total number of slots per hash value. |






<a name="bess.pb.L2Forward.Add()"/>

### L2Forward.Add()
The L2Forward module forwards traffic via exact match over the Ethernet
destination address. The command `add(...)`  allows you to specifiy a
MAC address and which gate the L2Forward module should direct it out of.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| entries | [L2Forward.Add().Entry](#bess.pb.L2Forward.Add().Entry) | repeated | A list of L2Forward entries. |






<a name="bess.pb.L2Forward.Add().Entry"/>

### L2Forward.Add().Entry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addr | [string](#string) |  | The MAC address to match |
| gate | [int64](#int64) |  | Which gate to send out traffic matching this address. |






<a name="bess.pb.L2Forward.Delete()"/>

### L2Forward.Delete()
The L2Forward module has a function `delete(...)` to remove a rule
from the MAC forwarding table.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated | The address to remove from the forwarding table |






<a name="bess.pb.L2Forward.Lookup()"/>

### L2Forward.Lookup()
The L2Forward module has a function `lookup(...)` to query what output gate
a given MAC address will be forwared to; it returns the gate ID number.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| addrs | [string](#string) | repeated | The MAC address to query for |






<a name="bess.pb.L2Forward.LookupResponse"/>

### L2Forward.LookupResponse
This message type provides the reponse to the L2Forward function `lookup(..)`.
It returns the gate that a requested MAC address is currently assigned to.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [uint64](#uint64) | repeated | The gate ID that the requested MAC address maps to |






<a name="bess.pb.L2Forward.Populate()"/>

### L2Forward.Populate()
The L2Forward module has a command `populate(...)` which allows for fast creation
of the forwarding table given a range of MAC addresses. The function takes in a
&#39;base&#39; MAC address, a count (number of MAC addresses), and a gate_id. The module
will route all MAC addresses starting from the base address, up to base&#43;count address
round-robin over gate_count total gates.
For example, `populate(base=&#39;11:22:33:44:00&#39;, count = 10, gate_count = 2) would
route addresses 11:22:33:44::(00, 02, 04, 06, 08) out a gate 0 and the odd-suffixed
addresses out gate 1.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| base | [string](#string) |  | The base MAC address |
| count | [int64](#int64) |  | How many addresses beyond base to populate into the routing table |
| gate_count | [int64](#int64) |  | How many gates to create in the L2Forward module. |






<a name="bess.pb.L2Forward.SetDefaultGate()"/>

### L2Forward.SetDefaultGate()
For traffic reaching the L2Forward module which does not match a MAC rule,
the function `set_default_gate(...)` allows you to specify a default gate
to direct unmatched traffic to.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [int64](#int64) |  | The default gate to forward traffic which matches no entry to. |






<a name="bess.pb.MACSwap()"/>

### MACSwap()
The MACSwap module takes no arguments. It swaps the src/destination MAC addresses
within a packet.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.Measure()"/>

### Measure()
The measure module tracks latencies, packets per second, and other statistics.
It should be paired with a Timestamp module, which attaches a timestamp to packets.
The measure module will log how long (in nanoseconds) it has been for each packet it received since it was timestamped.
This module is somewhat experimental and undergoing various changes.
There is a test for the the Measure module in [`bessctl/module_tests/timestamp.py`](https://github.com/NetSys/bess/blob/master/bessctl/module_tests/timestamp.py).

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [uint64](#uint64) |  | int64 warmup = 1; /// removed: instead of warmup delay, user should Clear()

/ Where to store the current time within the packet, offset in bytes. |
| jitter_sample_prob | [double](#double) |  | How often the module should sample packets for inter-packet arrival measurements (to measure jitter). |
| latency_ns_max | [uint64](#uint64) |  | maximum latency expected, in ns (default 0.1 s) |
| latency_ns_resolution | [uint32](#uint32) |  | resolution, in ns (default 100) |






<a name="bess.pb.Measure.GetSummary()"/>

### Measure.GetSummary()
The Measure module measures and collects latency/jitter data for packets
annotated by a Timestamp module. Note that Timestamp and Measure module must reside
on the server for accurate measurement (as a result, the most typical use case is
measuring roundtrip time).
Optionally, you can also retrieve percentile values by specifying points in
&#34;percentiles&#34;. For example, &#34;percentiles&#34; of [50.0, 99.0] will return
[median, 99&#39;th %-ile tail latency] in &#34;percentile_values_ns&#34; in the response.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| clear | [bool](#bool) |  | if true, the data will be all cleared after read |
| latency_percentiles | [double](#double) | repeated | ascending list of real numbers in [0.0, 100.0] |
| jitter_percentiles | [double](#double) | repeated | ascending list of real numbers in [0.0, 100.0] |






<a name="bess.pb.Measure.GetSummaryResponse"/>

### Measure.GetSummaryResponse
The Measure module function `get_summary()` returns the following values.
Note that the resolution value tells you how grainy the samples are,
e.g., 100 means that anything from 0-99 ns counts as &#34;0&#34;,
anything from 100-199 counts as &#34;100&#34;, and so on.  The average
is of samples using this graininess, but (being a result of division)
may not be a multiple of the resolution.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| timestamp | [double](#double) |  | Seconds since boot. |
| packets | [uint64](#uint64) |  | Total # of packets seen by this module. |
| bits | [uint64](#uint64) |  | Total # of bits seen by this module. |
| latency | [Measure.GetSummaryResponse.Histogram](#bess.pb.Measure.GetSummaryResponse.Histogram) |  |  |
| jitter | [Measure.GetSummaryResponse.Histogram](#bess.pb.Measure.GetSummaryResponse.Histogram) |  |  |






<a name="bess.pb.Measure.GetSummaryResponse.Histogram"/>

### Measure.GetSummaryResponse.Histogram



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| count | [uint64](#uint64) |  | Total # of measured data points, including above_range |
| above_range | [uint64](#uint64) |  | # of data points for the &#34;too large value&#34; bucket |
| resolution_ns | [uint64](#uint64) |  | resolution of measured data |
| min_ns | [uint64](#uint64) |  |  |
| avg_ns | [uint64](#uint64) |  |  |
| max_ns | [uint64](#uint64) |  |  |
| total_ns | [uint64](#uint64) |  |  |
| percentile_values_ns | [uint64](#uint64) | repeated |  |






<a name="bess.pb.Merge()"/>

### Merge()
The merge module takes no parameters. It has multiple input gates,
and passes out all packets from a single output gate.

__Input Gates__: many (configurable)
__Output Gates__: 1






<a name="bess.pb.MetadataTest()"/>

### MetadataTest()
The MetadataTest module is used for internal testing purposes.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| read | [MetadataTest().ReadEntry](#bess.pb.MetadataTest().ReadEntry) | repeated |  |
| write | [MetadataTest().WriteEntry](#bess.pb.MetadataTest().WriteEntry) | repeated |  |
| update | [MetadataTest().UpdateEntry](#bess.pb.MetadataTest().UpdateEntry) | repeated |  |






<a name="bess.pb.MetadataTest().ReadEntry"/>

### MetadataTest().ReadEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="bess.pb.MetadataTest().UpdateEntry"/>

### MetadataTest().UpdateEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="bess.pb.MetadataTest().WriteEntry"/>

### MetadataTest().WriteEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [string](#string) |  |  |
| value | [int64](#int64) |  |  |






<a name="bess.pb.MplsPop()"/>

### MplsPop()
The MPLS pop module removes MPLS labels

__Input Gates__: 1
__Output Gates__: 2


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| remove_eth_header | [bool](#bool) |  | Remove ETH header with the pop |
| next_eth_type | [uint32](#uint32) |  | The next ETH type to set |






<a name="bess.pb.NAT()"/>

### NAT()
The NAT module implements Dynamic IPv4 address/port translation,
rewriting packet source addresses with external addresses as specified,
and destination addresses for packets on the reverse direction.
L3/L4 checksums are updated correspondingly.
To see an example of NAT in use, see:
[`bess/bessctl/conf/samples/nat.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/nat.bess)

Currently only supports TCP/UDP/ICMP.
Note that address/port in packet payload (e.g., FTP) are NOT translated.

__Input Gates__: 2 (0 for internal-&gt;external, and 1 for external-&gt;internal direction)
__Output Gates__: 2 (same as the input gate)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ext_addrs | [NAT().ExternalAddress](#bess.pb.NAT().ExternalAddress) | repeated | list of external IP addresses |






<a name="bess.pb.NAT().ExternalAddress"/>

### NAT().ExternalAddress



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ext_addr | [string](#string) |  |  |
| port_ranges | [NAT().PortRange](#bess.pb.NAT().PortRange) | repeated |  |






<a name="bess.pb.NAT().PortRange"/>

### NAT().PortRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| begin | [uint32](#uint32) |  |  |
| end | [uint32](#uint32) |  |  |
| suspended | [bool](#bool) |  |  |






<a name="bess.pb.NoOp()"/>

### NoOp()
This module is used for testing purposes.






<a name="bess.pb.PortInc()"/>

### PortInc()
The PortInc module connects a physical or virtual port and releases
packets from it. PortInc does not support multiqueueing.
For details on how to configure PortInc using DPDK, virtual ports,
or libpcap, see the sidebar in the wiki.

__Input Gates__: 0
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) |  | The portname to connect to. |
| prefetch | [bool](#bool) |  | Whether or not to prefetch packets from the port. |






<a name="bess.pb.PortInc.SetBurst()"/>

### PortInc.SetBurst()
The module PortInc has a function `set_burst(...)` that allows you to specify the
maximum number of packets to be stored in a single PacketBatch released by
the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) |  | The maximum &#34;burst&#34; of packets (ie, the maximum batch size) |






<a name="bess.pb.PortOut()"/>

### PortOut()
The PortOut module connects to a physical or virtual port and pushes
packets to it. For details on how to configure PortOut with DPDK,
virtual ports, libpcap, etc, see the sidebar in the wiki.

__Input Gates__: 1
__Output Gates__: 0


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) |  | The portname to connect to. |






<a name="bess.pb.Queue()"/>

### Queue()
The Queue module implements a simple packet queue.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) |  | The maximum number of packets to store in the queue. |
| prefetch | [bool](#bool) |  | When prefetch is enabled, the module will perform CPU prefetch on the first 64B of each packet onto CPU L1 cache. Default value is false. |
| backpressure | [bool](#bool) |  | When backpressure is enabled, the module will notify upstream if it is overloaded. |






<a name="bess.pb.Queue.GetStatus()"/>

### Queue.GetStatus()
Modules that are queues or contain queues may contain functions
`get_status()` that return Queue.GetStatusResponse.






<a name="bess.pb.Queue.GetStatusResponse"/>

### Queue.GetStatusResponse
Modules that are queues or contain queues may contain functions
`get_status()` that take no parameters and returns the queue occupancy and
size.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| count | [uint64](#uint64) |  | The number of packets currently in the queue. |
| size | [uint64](#uint64) |  | The maximum number of packets the queue can contain. |
| enqueued | [uint64](#uint64) |  | total enqueued |
| dequeued | [uint64](#uint64) |  | total dequeued |
| dropped | [uint64](#uint64) |  | total dropped |






<a name="bess.pb.Queue.SetBurst()"/>

### Queue.SetBurst()
The module Queue has a function `set_burst(...)` that allows you to specify
the maximum number of packets to be stored in a single PacketBatch released
by the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) |  | The maximum &#34;burst&#34; of packets (ie, the maximum batch size) |






<a name="bess.pb.Queue.SetSize()"/>

### Queue.SetSize()
The module Queue has a function `set_size(...)` that allows specifying the
size of the queue in total number of packets.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) |  | The maximum number of packets to store in the queue. |






<a name="bess.pb.QueueInc()"/>

### QueueInc()
The module QueueInc produces input packets from a physical or virtual port.
Unlike PortInc, it supports multiqueue ports.
For details on how to configure QueueInc with DPDK, virtualports,
libpcap, etc, see the sidebar in the wiki.

__Input Gates__: 0
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) |  | The portname to connect to (read from). |
| qid | [uint64](#uint64) |  | The queue on that port to read from. qid starts from 0. |
| prefetch | [bool](#bool) |  | When prefetch is enabled, the module will perform CPU prefetch on the first 64B of each packet onto CPU L1 cache. Default value is false. |






<a name="bess.pb.QueueInc.SetBurst()"/>

### QueueInc.SetBurst()
The module QueueInc has a function `set_burst(...)` that allows you to specify
the maximum number of packets to be stored in a single PacketBatch released
by the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) |  | The maximum &#34;burst&#34; of packets (ie, the maximum batch size) |






<a name="bess.pb.QueueOut()"/>

### QueueOut()
The QueueOut module releases packets to a physical or virtual port.
Unlike PortOut, it supports multiqueue ports.
For details on how to configure QueueOut with DPDK, virtualports,
libpcap, etc, see the sidebar in the wiki.

__Input Gates__: 1
__Output Gates__: 0


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| port | [string](#string) |  | The portname to connect to. |
| qid | [uint64](#uint64) |  | The queue on that port to write out to. |






<a name="bess.pb.RandomSplit()"/>

### RandomSplit()
The RandomSplit module randomly split/drop packets

__InputGates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drop_rate | [double](#double) |  | Probability of dropping packet. |
| gates | [int64](#int64) | repeated | A list of gate numbers to split the traffic. |






<a name="bess.pb.RandomSplit.SetDroprate()"/>

### RandomSplit.SetDroprate()
The RandomSplit module has a function `set_droprate(...)` which specifies
the probability of dropping packets


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drop_rate | [double](#double) |  | Probability of dropping packet. |






<a name="bess.pb.RandomSplit.SetGates()"/>

### RandomSplit.SetGates()
The RandomSplit module has a function `set_gates(...)` which changes
the total number of output gates in the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to split the traffic. |






<a name="bess.pb.RandomUpdate()"/>

### RandomUpdate()
The RandomUpdate module rewrites a specified field (`offset` and `size`) in a packet
with a random value between a specified min and max values.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [RandomUpdate().Field](#bess.pb.RandomUpdate().Field) | repeated | A list of Random Update Fields. |






<a name="bess.pb.RandomUpdate().Field"/>

### RandomUpdate().Field
RandomUpdate&#39;s Field specifies where to rewrite, and what values to rewrite
in each packet processed.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) |  | Offset in bytes of where to rewrite. |
| size | [uint64](#uint64) |  | The number of bytes to write. |
| min | [uint64](#uint64) |  | The minimum value to insert into the packet. |
| max | [uint64](#uint64) |  | The maximum value to insert into the packet. |






<a name="bess.pb.RandomUpdate.Clear()"/>

### RandomUpdate.Clear()
The function `clear()` for RandomUpdate takes no parameters and clears all
state in the module.






<a name="bess.pb.Replicate()"/>

### Replicate()
The Replicate module makes copies of a packet sending one copy out over each
of n output gates.

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to send packet copies to. |






<a name="bess.pb.Replicate.SetGates()"/>

### Replicate.SetGates()
The Replicate module has a function `set_gates(...)` which changes
the total number of output gates in the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to replicate the traffic over. |






<a name="bess.pb.Rewrite()"/>

### Rewrite()
The Rewrite module replaces an entire packet body with a packet &#34;template&#34;
converting all packets that pass through to copies of the of one of
the templates.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| templates | [bytes](#bytes) | repeated | A list of bytestrings representing packet templates. |






<a name="bess.pb.Rewrite.Clear()"/>

### Rewrite.Clear()
The function `clear()` for Rewrite takes no parameters and clears all state
in the module.






<a name="bess.pb.RoundRobin()"/>

### RoundRobin()
The RoundRobin module splits packets from one input gate across multiple output
gates.

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to split packets across. |
| mode | [string](#string) |  | Whether to split across gate with every `&#39;packet&#39;` or every `&#39;batch&#39;`. |






<a name="bess.pb.RoundRobin.SetGates()"/>

### RoundRobin.SetGates()
The RoundRobin module has a function `set_gates(...)` which changes
the total number of output gates in the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gates | [int64](#int64) | repeated | A list of gate numbers to round-robin the traffic over. |






<a name="bess.pb.RoundRobin.SetMode()"/>

### RoundRobin.SetMode()
The RoundRobin module has a function `set_mode(...)` which specifies whether
to balance traffic across gates per-packet or per-batch.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mode | [string](#string) |  | whether to perform `&#39;packet&#39;` or `&#39;batch&#39;` round robin partitioning. |






<a name="bess.pb.SetMetadata()"/>

### SetMetadata()
The SetMetadata module adds metadata attributes to packets, which are not stored
or sent out with packet data. For examples of SetMetadata use, see
[`bess/bessctl/conf/attr_match.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/metadata/attr_match.bess)

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attrs | [SetMetadata().Attribute](#bess.pb.SetMetadata().Attribute) | repeated | A list of attributes to attach to the packet. |






<a name="bess.pb.SetMetadata().Attribute"/>

### SetMetadata().Attribute
SetMetadata Attribute describes a metadata attribute and value to attach to every packet.
If copying data from a packet buffer, SetMetadata can also logically shift
then mask the value before storing it as metadata, i.e.,
metadata_value = (packet_value &gt;&gt; `rshift_bits`) &amp; `mask`.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) |  | The metadata attribute name. |
| size | [uint64](#uint64) |  | The size of values stored in this attribute in bytes. |
| value_int | [uint64](#uint64) |  | An integer value to store in the packet (host-order). |
| value_bin | [bytes](#bytes) |  | A binary value to store in the packet (host-order). |
| offset | [int32](#int32) |  | An index in the packet data to store copy into the metadata attribute. |
| mask | [bytes](#bytes) |  | An array of bit masks to apply to each of the bytes copied starting from `offset`. If empty, the mask `[0xFF,....,0xFF]` will be used. |
| rshift_bits | [int32](#int32) |  | The number of bits to shift the value at `offset` by before masking. Must be a multiple of 8. Positive and negative values represent right and left shifts respectively. |






<a name="bess.pb.Sink()"/>

### Sink()
The sink module drops all packets that are sent to it.

__Input Gates__: 1
__Output Gates__: 0






<a name="bess.pb.Source()"/>

### Source()
The Source module generates packets with no payload contents.

__Input Gates__: 0
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) |  | The size (in bytes) of packet data to produce. |






<a name="bess.pb.Source.SetBurst()"/>

### Source.SetBurst()
The Source module has a function `set_burst(...)` which
specifies the maximum number of packets to release in a single packetbatch
from the module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| burst | [uint64](#uint64) |  | The maximum number of packets to release in a packetbatch from the module. |






<a name="bess.pb.Source.SetPktSize()"/>

### Source.SetPktSize()
The Source module has a function `set_pkt_size(...)` which specifies the size
of packets to be produced by the Source module.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pkt_size | [uint64](#uint64) |  | The size (in bytes) of the packets for Source to create. |






<a name="bess.pb.Split()"/>

### Split()
The Split module is a basic classifier which directs packets out a gate
based on data in the packet (e.g., if the read in value is 3, the packet
is directed out output gate 3).

__Input Gates__: 1
__Output Gates__: many (up to 2^(size * 8))


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [uint64](#uint64) |  | The size of the value to read in bytes |
| attribute | [string](#string) |  | The name of the metadata field to read. |
| offset | [int64](#int64) |  | The offset (in bytes) of the data field to read. |






<a name="bess.pb.StaticNAT()"/>

### StaticNAT()
Static NAT module implements one-to-one translation of source/destination
IPv4 addresses. No port number is translated.
L3/L4 checksums are updated correspondingly.
To see an example of NAT in use, see:
[`bess/bessctl/conf/samples/nat.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/nat.bess)

Forward direction (from input gate 0 to output gate 0):
 - Source IP address is updated, from internal to external address.
Reverse direction (from input gate 1 to output gate 1):
 - Destination IP address is updated, from external to internal address.
If the original address is outside any of the ranges, packets are forwarded
without NAT.

Note that address in packet payload (e.g., FTP) are NOT translated.

__Input Gates__: 2 (0 for internal-&gt;external, and 1 for external-&gt;internal direction)
__Output Gates__: 2 (same as the input gate)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| pairs | [StaticNAT().AddressRangePair](#bess.pb.StaticNAT().AddressRangePair) | repeated |  |






<a name="bess.pb.StaticNAT().AddressRange"/>

### StaticNAT().AddressRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| start | [string](#string) |  | first IP address to use |
| end | [string](#string) |  | last IP address to use |






<a name="bess.pb.StaticNAT().AddressRangePair"/>

### StaticNAT().AddressRangePair



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| int_range | [StaticNAT().AddressRange](#bess.pb.StaticNAT().AddressRange) |  |  |
| ext_range | [StaticNAT().AddressRange](#bess.pb.StaticNAT().AddressRange) |  | should be the same size as int_range |






<a name="bess.pb.Timestamp()"/>

### Timestamp()
The timestamp module takes an offset parameter. It inserts the current
time in nanoseconds into the packet, to be used for latency measurements
alongside the Measure module.  The default offset is after an IPv4 UDP
header.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [uint64](#uint64) |  |  |






<a name="bess.pb.Update()"/>

### Update()
The Update module rewrites a field in a packet&#39;s data with a specific value.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [Update().Field](#bess.pb.Update().Field) | repeated | A list of Update Fields. |






<a name="bess.pb.Update().Field"/>

### Update().Field
Update Field describes where in a packet&#39;s data to rewrite, and with what value.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| offset | [int64](#int64) |  | The offset in the packet in bytes to rewrite at. |
| size | [uint64](#uint64) |  | The number of bytes to rewrite (max 8 bytes). |
| value | [uint64](#uint64) |  | The value to write into the packet, max 8 bytes. |






<a name="bess.pb.Update.Clear()"/>

### Update.Clear()
The function `clear()` for Update takes no parameters and clears all state in
the module.






<a name="bess.pb.UrlFilter()"/>

### UrlFilter()
The URLFilter performs TCP reconstruction over a flow and blocks
connections which mention a banned URL.

__Input Gates__: 2
__Output Gates__: 2

Note that the add() command takes this same argument, and the
clear() command takes an empty argument.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| blacklist | [UrlFilter().Url](#bess.pb.UrlFilter().Url) | repeated | A list of Urls to block. |






<a name="bess.pb.UrlFilter().Url"/>

### UrlFilter().Url
A URL consists of a host and a path.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| host | [string](#string) |  | Host field, e.g. &#34;www.google.com&#34; |
| path | [string](#string) |  | Path prefix, e.g. &#34;/&#34; |






<a name="bess.pb.UrlFilterConfig"/>

### UrlFilterConfig
The runtime configuration of a URLFilter is the current
blacklist.  This means that getting the () gets an *empty*
list: we assume anyone using get_initial_arg is also using
get_runtime_config.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| blacklist | [UrlFilter().Url](#bess.pb.UrlFilter().Url) | repeated |  |






<a name="bess.pb.VLANPop()"/>

### VLANPop()
VLANPop removes the VLAN tag.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.VLANPush()"/>

### VLANPush()
VLANPush appends a VLAN tag with a specified TCI value.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| tci | [uint64](#uint64) |  | The TCI value to insert in the VLAN tag. |






<a name="bess.pb.VLANSplit()"/>

### VLANSplit()
Splits packets across output gates according to VLAN id (e.g., id 3 goes out gate 3).

__Input Gates__: 1
__Output Gates__: many






<a name="bess.pb.VXLANDecap()"/>

### VXLANDecap()
VXLANDecap module decapsulates a VXLAN header on a packet.

__Input Gates__: 1
__Output Gates__: 1






<a name="bess.pb.VXLANEncap()"/>

### VXLANEncap()
VXLANEncap module wraps a packet in a VXLAN header with a specified destination port.

__Input Gates__: 1
__Output Gates__: 1


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| dstport | [uint64](#uint64) |  | The destination UDP port |






<a name="bess.pb.WildcardMatch()"/>

### WildcardMatch()
The WildcardMatch module matches over multiple fields in a packet and
pushes packets that do match out a specified gate, and those that don&#39;t out a default
gate. WildcardMatch is initialized with the fields it should inspect over,
rules are added via the `add(...)` function.
An example of WildcardMatch is in [`bess/bessctl/conf/samples/wildcardmatch.bess`](https://github.com/NetSys/bess/blob/master/bessctl/conf/samples/wildcardmatch.bess)

__Input Gates__: 1
__Output Gates__: many (configurable)


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| fields | [Field](#bess.pb.Field) | repeated | A list of WildcardMatch fields. |






<a name="bess.pb.WildcardMatch.Add()"/>

### WildcardMatch.Add()
The module WildcardMatch has a command `add(...)` which inserts a new rule
into the WildcardMatch module. For an example of code using WilcardMatch see
`bess/bessctl/conf/samples/wildcardmatch.bess`.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) |  | Traffic matching this new rule will be sent to this gate. |
| priority | [int64](#int64) |  | If a packet matches multiple rules, the rule with higher priority will be applied. If priorities are equal behavior is undefined. |
| values | [FieldData](#bess.pb.FieldData) | repeated | The values to check for in each field. |
| masks | [FieldData](#bess.pb.FieldData) | repeated | The bitmask for each field -- set `0x0` to ignore the field altogether. |






<a name="bess.pb.WildcardMatch.Clear()"/>

### WildcardMatch.Clear()
The function `clear()` for WildcardMatch takes no parameters, it clears
all state in the WildcardMatch module (is equivalent to calling delete for all rules)






<a name="bess.pb.WildcardMatch.Delete()"/>

### WildcardMatch.Delete()
The module WildcardMatch has a command `delete(...)` which removes a rule -- simply specify the values and masks from the previously inserted rule to remove them.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| values | [FieldData](#bess.pb.FieldData) | repeated | The values being checked for in the rule |
| masks | [FieldData](#bess.pb.FieldData) | repeated | The bitmask from the rule. |






<a name="bess.pb.WildcardMatch.SetDefaultGate()"/>

### WildcardMatch.SetDefaultGate()
For traffic which does not match any rule in the WildcardMatch module,
the `set_default_gate(...)` function specifies which gate to send this extra traffic to.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gate | [uint64](#uint64) |  |  |






<a name="bess.pb.WildcardMatchConfig"/>

### WildcardMatchConfig
WildcardMatchConfig represents the current runtime configuration
of a WildcardMatch module, as returned by get_runtime_config and
set by set_runtime_config.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| default_gate | [uint64](#uint64) |  |  |
| rules | [WildcardMatch.Add()](#bess.pb.WildcardMatch.Add()) | repeated |  |






<a name="bess.pb.WorkerSplit()"/>

### WorkerSplit()
WorkerSplit splits packets based on the worker calling ProcessBatch(). It has
two modes.
1) Packets from worker `x` are mapped to output gate `x`. This is the default
   mode.
2) When the `worker_gates` field is set, packets from a worker `x` are mapped
   to `worker_gates[x]`.  In this mode, packet batches from workers not
   mapped to an output gate will be dropped.

Calling the `reset` command with an empty `worker_gates` field will revert
WorkerSplit to the default mode.

__Input Gates__: 1
__Output Gates__: many


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| worker_gates | [WorkerSplit().WorkerGatesEntry](#bess.pb.WorkerSplit().WorkerGatesEntry) | repeated | ogate -&gt; worker mask |






<a name="bess.pb.WorkerSplit().WorkerGatesEntry"/>

### WorkerSplit().WorkerGatesEntry



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| key | [uint32](#uint32) |  |  |
| value | [uint32](#uint32) |  |  |





 

 

 

 



<a name="service.proto"/>
<p align="right"><a href="#top">Top</a></p>

## service.proto


 

 

 


<a name="bess.pb.BESSControl"/>

### BESSControl


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| GetVersion | [EmptyRequest](#bess.pb.EmptyRequest) | [VersionResponse](#bess.pb.EmptyRequest) | Query version of bessd |
| ResetAll | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Reset the current packet processing datapath to the initial state. / / This command is identical to the following sequence: / ResetModules() / ResetPorts() / ResetTcs() / ResetWorkers() / As it clears everything, BESS should appear as if the daemon has freshly / started (if not, it is a bug; please report). / / NOTE: There should be no running worker to run this command. |
| KillBess | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Terminate the BESS daemon. / / BESS daemon shuts off in a graceful manner. Note that this command is / &#34;asynchronous&#34;: this command doesn&#39;t block until the BESS daemon has / shut off. / / NOTE: There should be no running worker to run this command. / FIXME: rename (e.g., Terminate) |
| ImportPlugin | [ImportPluginRequest](#bess.pb.ImportPluginRequest) | [EmptyResponse](#bess.pb.ImportPluginRequest) | Import a plugin / / At the moment plugins can only contain module types, / but might also support drivers/hooks/schedulers in the future. |
| UnloadPlugin | [UnloadPluginRequest](#bess.pb.UnloadPluginRequest) | [EmptyResponse](#bess.pb.UnloadPluginRequest) | Unload a plugin / / At the moment plugins can only contain module types, / but might also support drivers/hooks/schedulers in the future. |
| ListPlugins | [EmptyRequest](#bess.pb.EmptyRequest) | [ListPluginsResponse](#bess.pb.EmptyRequest) | List imported plugins / / At the moment plugins can only contain module types, / but might also support drivers/hooks/schedulers in the future. |
| PauseAll | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Pause all running workers temporarily / / Some RPC commands to BESS or individual modules/ports require that / threads must be inactive, to avoid race conditions. / For such commands, use PauseALl at the beginning and ResumeAll at the end. / PauseAll() / Some.1() / Some.2() / ... / ResumeAll() / Keep the duration as short as possible, to avoid packet drops. |
| PauseWorker | [PauseWorkerRequest](#bess.pb.PauseWorkerRequest) | [EmptyResponse](#bess.pb.PauseWorkerRequest) | Pause the specified worker temporarily / / Some RPC commands to BESS or individual modules/ports require that / threads must be inactive, to avoid race conditions. / For such commands, use PauseWorker at the beginning and ResumeWorker at the end. / PauseWorker(0) / Some.1() / Some.2() / ... / ResumeWorker(0) / Keep the duration as short as possible, to avoid packet drops. |
| ResumeWorker | [ResumeWorkerRequest](#bess.pb.ResumeWorkerRequest) | [EmptyResponse](#bess.pb.ResumeWorkerRequest) | Resume the specified worker |
| ResumeAll | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Resume all paused workers |
| ResetWorkers | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Remove all existing workers / / NOTE: There should be no running worker to run this command. |
| ListWorkers | [EmptyRequest](#bess.pb.EmptyRequest) | [ListWorkersResponse](#bess.pb.EmptyRequest) | Enumerate all existing workers |
| AddWorker | [AddWorkerRequest](#bess.pb.AddWorkerRequest) | [EmptyResponse](#bess.pb.AddWorkerRequest) | Create a new worker / / NOTE: There should be no running worker to run this command. |
| DestroyWorker | [DestroyWorkerRequest](#bess.pb.DestroyWorkerRequest) | [EmptyResponse](#bess.pb.DestroyWorkerRequest) | Remove a single worker / / NOTE: There should be no running worker to run this command. |
| ResetTcs | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Remove all existing traffic classes / / NOTE: There should be no running worker to run this command. |
| ListTcs | [ListTcsRequest](#bess.pb.ListTcsRequest) | [ListTcsResponse](#bess.pb.ListTcsRequest) | Enumerate all existing workers |
| CheckSchedulingConstraints | [EmptyRequest](#bess.pb.EmptyRequest) | [CheckSchedulingConstraintsResponse](#bess.pb.EmptyRequest) | Check scheduling contraints |
| AddTc | [AddTcRequest](#bess.pb.AddTcRequest) | [EmptyResponse](#bess.pb.AddTcRequest) | Create a new traffic class / / NOTE: There should be no running worker to run this command. |
| UpdateTcParams | [UpdateTcParamsRequest](#bess.pb.UpdateTcParamsRequest) | [EmptyResponse](#bess.pb.UpdateTcParamsRequest) | Update parameters of an existing traffic class / / NOTE: There should be no running worker to run this command. |
| UpdateTcParent | [UpdateTcParentRequest](#bess.pb.UpdateTcParentRequest) | [EmptyResponse](#bess.pb.UpdateTcParentRequest) | Change parent (and child arguments) of an existing traffic class / / NOTE: There should be no running worker to run this command. |
| GetTcStats | [GetTcStatsRequest](#bess.pb.GetTcStatsRequest) | [GetTcStatsResponse](#bess.pb.GetTcStatsRequest) | Collect statistics of a traffic class |
| ListDrivers | [EmptyRequest](#bess.pb.EmptyRequest) | [ListDriversResponse](#bess.pb.EmptyRequest) | Enumerate all port drivers available |
| GetDriverInfo | [GetDriverInfoRequest](#bess.pb.GetDriverInfoRequest) | [GetDriverInfoResponse](#bess.pb.GetDriverInfoRequest) | Query detailed information of a port driver |
| ResetPorts | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Remove all initialized ports / / Will fail if there are modules that are still using ports. / (e.g., PortInc, PortOut, QueueInc, QueueOut) / / NOTE: There should be no running worker to run this command. |
| ListPorts | [EmptyRequest](#bess.pb.EmptyRequest) | [ListPortsResponse](#bess.pb.EmptyRequest) | Enumerate all initialized ports |
| CreatePort | [CreatePortRequest](#bess.pb.CreatePortRequest) | [CreatePortResponse](#bess.pb.CreatePortRequest) | Create a new port from the specified driver |
| DestroyPort | [DestroyPortRequest](#bess.pb.DestroyPortRequest) | [EmptyResponse](#bess.pb.DestroyPortRequest) | Remove a port / / The port should not be being used by a port-related module. / (e.g., PortInc, PortOut, QueueInc, QueueOut) |
| SetPortConf | [SetPortConfRequest](#bess.pb.SetPortConfRequest) | [EmptyResponse](#bess.pb.SetPortConfRequest) | Runtime-updatable configuration |
| GetPortConf | [GetPortConfRequest](#bess.pb.GetPortConfRequest) | [GetPortConfResponse](#bess.pb.GetPortConfRequest) |  |
| GetPortStats | [GetPortStatsRequest](#bess.pb.GetPortStatsRequest) | [GetPortStatsResponse](#bess.pb.GetPortStatsRequest) | Collect port statistics / / At the moment, per-queue stats are not supported. |
| GetLinkStatus | [GetLinkStatusRequest](#bess.pb.GetLinkStatusRequest) | [GetLinkStatusResponse](#bess.pb.GetLinkStatusRequest) | Query link status |
| ListMclass | [EmptyRequest](#bess.pb.EmptyRequest) | [ListMclassResponse](#bess.pb.EmptyRequest) | Enumerate all module types available |
| GetMclassInfo | [GetMclassInfoRequest](#bess.pb.GetMclassInfoRequest) | [GetMclassInfoResponse](#bess.pb.GetMclassInfoRequest) | Query detailed information of a module type |
| ResetModules | [EmptyRequest](#bess.pb.EmptyRequest) | [EmptyResponse](#bess.pb.EmptyRequest) | Remove all modules. / / This RPC will always succeed (unless there is a running worker) / / NOTE: There should be no running worker to run this command. |
| ListModules | [EmptyRequest](#bess.pb.EmptyRequest) | [ListModulesResponse](#bess.pb.EmptyRequest) | Enumerate all initialized modules |
| CreateModule | [CreateModuleRequest](#bess.pb.CreateModuleRequest) | [CreateModuleResponse](#bess.pb.CreateModuleRequest) | Create a new module instance from the given module type / / NOTE: There should be no running worker to run this command. |
| DestroyModule | [DestroyModuleRequest](#bess.pb.DestroyModuleRequest) | [EmptyResponse](#bess.pb.DestroyModuleRequest) | Destroy an exsting module / / If the module is connected to other modules&#39; input/output gate, they are / disconnected first. All tasks created by the module will also be destoyed. / / NOTE: There should be no running worker to run this command. |
| GetModuleInfo | [GetModuleInfoRequest](#bess.pb.GetModuleInfoRequest) | [GetModuleInfoResponse](#bess.pb.GetModuleInfoRequest) | Fetch detailed information of an module instance |
| ConnectModules | [ConnectModulesRequest](#bess.pb.ConnectModulesRequest) | [EmptyResponse](#bess.pb.ConnectModulesRequest) | Connect two modules. / / Connect between m1&#39;s ogate and n2&#39;s igate (i.e., ackets sent to m1&#39;s ogate / will be fed to m2&#39;s igate). The oate can be connected to only one igate, / while the igate can be connected to multiple output gates. / / NOTE: There should be no running worker to run this command. |
| DisconnectModules | [DisconnectModulesRequest](#bess.pb.DisconnectModulesRequest) | [EmptyResponse](#bess.pb.DisconnectModulesRequest) | Disconnect two modules. / / It removes a connection between two modules (you specify the previous one / and its output gate). All packets coming out from the ogate will be / dropped. Once disconnected, the ogate can be connected / to any input gate. / / NOTE: There should be no running worker to run this command. |
| DumpMempool | [DumpMempoolRequest](#bess.pb.DumpMempoolRequest) | [DumpMempoolResponse](#bess.pb.DumpMempoolRequest) | Dump various stats about BESS&#39;s packet pools |
| Module. | [.Request](#bess.pb..Request) | [.Response](#bess.pb..Request) | Send a command to the specified module instance. / / Each module type defines a list of modyle-specific commands, which / allow external programs to communicate with the module at runtime. / See module_msg.proto for details. / / NOTE: Some commands cannot be used if there are running workers. / For those commands you must pause all workers first. |
| ListGateHookClass | [EmptyRequest](#bess.pb.EmptyRequest) | [ListGateHookClassResponse](#bess.pb.EmptyRequest) | Enumerate all gatehook types available |
| GetGateHookClassInfo | [GetGateHookClassInfoRequest](#bess.pb.GetGateHookClassInfoRequest) | [GetGateHookClassInfoResponse](#bess.pb.GetGateHookClassInfoRequest) | Query detailed information of a gatehook type |
| ConfigureGateHook | [ConfigureGateHookRequest](#bess.pb.ConfigureGateHookRequest) | [ConfigureGateHookResponse](#bess.pb.ConfigureGateHookRequest) | Enable/Disable a gate hook. |
| ListGateHooks | [EmptyRequest](#bess.pb.EmptyRequest) | [ListGateHooksResponse](#bess.pb.EmptyRequest) | Enumerate all gatehook installed |
| GateHook. | [GateHook.Request](#bess.pb.GateHook.Request) | [.Response](#bess.pb.GateHook.Request) | Send command to gate hook instance. |
| ConfigureResumeHook | [ConfigureResumeHookRequest](#bess.pb.ConfigureResumeHookRequest) | [.Response](#bess.pb.ConfigureResumeHookRequest) | Enable/Disable a resume hook. |

 



<a name="util_msg.proto"/>
<p align="right"><a href="#top">Top</a></p>

## util_msg.proto
This file contains some standard &#34;types&#34; for messages to/from BESS


<a name="bess.pb.Field"/>

### Field
The Field message represents one field in a packet -- either stored in metadata or in the packet body.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| attr_name | [string](#string) |  | The metadata attribute assigned to store the data |
| offset | [uint32](#uint32) |  | The offset in bytes to store the data into |
| num_bytes | [uint32](#uint32) |  | The size of the data in bytes |






<a name="bess.pb.FieldData"/>

### FieldData
The FieldData message encodes a value to insert into a packet; the value can be supplied as either an int or a bytestring.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value_bin | [bytes](#bytes) |  | The value as a bytestring |
| value_int | [uint64](#uint64) |  | The value in integer format |





 

 

 

 



## Scalar Value Types

| .proto Type | Notes | C++ Type | Java Type | Python Type |
| ----------- | ----- | -------- | --------- | ----------- |
| <a name="double" /> double |  | double | double | float |
| <a name="float" /> float |  | float | float | float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long |
| <a name="bool" /> bool |  | bool | boolean | boolean |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str |


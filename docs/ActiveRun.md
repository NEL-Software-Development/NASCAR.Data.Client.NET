# NASCAR.Data.Client.Model.ActiveRun
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ElapsedTime** | **int?** | Elapsed timing value in milliseconds; null when unavailable. | [optional] 
**ElapsedTimeContext** | **string** | Clock represented by elapsed_time: race, session, or unavailable. | [optional] 
**LastUpdated** | **DateTimeOffset?** | Timestamp of the newest source record included in this response. | [optional] 
**DataAgeSeconds** | **long?** | Age of the newest source record in seconds at response generation. | [optional] 
**IsStale** | **bool?** | Whether the source data is older than two minutes at response generation. | [optional] 
**RaceId** | **int?** | Associated race identifier | [optional] 
**HistoryRaceId** | **int?** | Historical race identifier | [optional] [default to -1]
**Name** | **string** | The name of the run | [optional] 
**TimingRunId** | **int?** | The unique identifier for the run from the timing system | [optional] 
**RunId** | **int?** | The API Run identifier | [optional] 
**StartTime** | **DateTimeOffset?** | Scheduled start time | [optional] 
**RunState** | [**RunState**](RunState.md) |  | [optional] 
**RunType** | [**RunType**](RunType.md) |  | [optional] 
**Duration** | **int?** | The scheduled duration of the run in seconds | [optional] 
**FlagState** | **string** | Current flag state (Green, Yellow, Red, Checkered, White, Stop, NoActiveFlag, Warm, Invalid) | [optional] 
**Flags** | [**Collection&lt;Flag&gt;**](Flag.md) | Flags associated with this run | [optional] 
**Entries** | [**Collection&lt;RunEntry&gt;**](RunEntry.md) | Run entries (vehicles and drivers participating in this run) | [optional] 
**Results** | [**Collection&lt;RunResult&gt;**](RunResult.md) | Current results for this run | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


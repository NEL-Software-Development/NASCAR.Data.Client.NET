# NASCAR.Data.Client.Model.QualifyingRunResults
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ElapsedTime** | **int?** | Elapsed timing value in milliseconds; null when unavailable. | [optional] 
**ElapsedTimeContext** | **string** | Clock represented by elapsed_time: race, session, or unavailable. | [optional] 
**LastUpdated** | **DateTimeOffset?** | Timestamp of the newest source record included in this response. | [optional] 
**DataAgeSeconds** | **long?** | Age of the newest source record in seconds at response generation. | [optional] 
**IsStale** | **bool?** | Whether the source data is older than two minutes at response generation. | [optional] 
**RunName** | **string** | Run name | [optional] 
**RunState** | **string** | Run state:  (Inactive, Active, Completed) | [optional] 
**FlagState** | **string** | Flag state:  (Green, Yellow, Red, Checkered, White, Stop, NoActiveFlag, Warm, Invalid) | [optional] 
**Round** | **int?** | Qualifying round: 0-3 | [optional] 
**Group** | **string** | Qualifying group: A, B, (empty) | [optional] 
**TimeLimit** | **int?** | Time limit (in seconds) for the round | [optional] 
**Results** | [**Collection&lt;QualifyingResult&gt;**](QualifyingResult.md) | Qualifying results | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


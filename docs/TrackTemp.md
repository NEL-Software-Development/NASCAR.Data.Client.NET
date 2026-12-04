# NASCAR.Data.Client.Model.TrackTemp
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RaceId** | **int?** | Requested race identifier for race-filtered queries; otherwise the most recently  attributed race. A shared reading can be associated with multiple races.  0 when the reading could not be attributed to a race  (e.g. a live reading taken while no race is currently active). | [optional] 
**TrackId** | **int?** | Associated track identifier, resolved from the race when available. 0 when the reading  could not be attributed to a race (e.g. a live reading taken while no race is currently active). | [optional] 
**DecoderId** | **int?** | Unique decoder identifier given to the decoder that received this reading | [optional] 
**TriggerId** | **int?** | Unique track sensor identifier given to each track sensor | [optional] 
**Name** | **string** | Name of the timeline/loop the sensor is assigned to, including surface location when known | [optional] 
**TemperatureCelsius** | **double?** | Track sensor temperature, in Celsius | [optional] 
**TemperatureFahrenheit** | **double?** | Track sensor temperature, in Fahrenheit | [optional] 
**TimeOfDay** | **DateTimeOffset?** | Time of day the temperature was collected | [optional] 
**Latitude** | **double?** | Latitude of the decoder receiving data from the track sensor, in decimal degrees | [optional] 
**Longitude** | **double?** | Longitude of the decoder receiving data from the track sensor, in decimal degrees | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


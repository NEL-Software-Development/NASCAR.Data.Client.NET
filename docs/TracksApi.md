# NASCAR.Data.Client.Api.TracksApi

All URIs are relative to */api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**TrackDetailsGet**](TracksApi.md#trackdetailsget) | **GET** /track-details | Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.
[**TracksGet**](TracksApi.md#tracksget) | **GET** /tracks | Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.
[**TracksTempGet**](TracksApi.md#trackstempget) | **GET** /tracks/temp | Retrieves track surface temperature readings from trackside sensors.

<a name="trackdetailsget"></a>
# **TrackDetailsGet**
> TrackDetails TrackDetailsGet (int? trackId = null)

Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.

### Example
```csharp
using System;
using System.Diagnostics;
using NASCAR.Data.Client.Api;
using NASCAR.Data.Client.Client;
using NASCAR.Data.Client.Model;

namespace Example
{
    public class TrackDetailsGetExample
    {
        public void main()
        {

            var apiInstance = new TracksApi();
            var trackId = 56;  // int? | The unique identifier of the track. (optional) 

            try
            {
                // Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.
                TrackDetails result = apiInstance.TrackDetailsGet(trackId);
                Debug.WriteLine(result);
            }
            catch (Exception e)
            {
                Debug.Print("Exception when calling TracksApi.TrackDetailsGet: " + e.Message );
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **trackId** | **int?**| The unique identifier of the track. | [optional] 

### Return type

[**TrackDetails**](TrackDetails.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
<a name="tracksget"></a>
# **TracksGet**
> Collection<Track> TracksGet ()

Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.

### Example
```csharp
using System;
using System.Diagnostics;
using NASCAR.Data.Client.Api;
using NASCAR.Data.Client.Client;
using NASCAR.Data.Client.Model;

namespace Example
{
    public class TracksGetExample
    {
        public void main()
        {

            var apiInstance = new TracksApi();

            try
            {
                // Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.
                Collection&lt;Track&gt; result = apiInstance.TracksGet();
                Debug.WriteLine(result);
            }
            catch (Exception e)
            {
                Debug.Print("Exception when calling TracksApi.TracksGet: " + e.Message );
            }
        }
    }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**Collection<Track>**](Track.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)
<a name="trackstempget"></a>
# **TracksTempGet**
> Collection<TrackTemp> TracksTempGet (int? raceId = null)

Retrieves track surface temperature readings from trackside sensors.

### Example
```csharp
using System;
using System.Diagnostics;
using NASCAR.Data.Client.Api;
using NASCAR.Data.Client.Client;
using NASCAR.Data.Client.Model;

namespace Example
{
    public class TracksTempGetExample
    {
        public void main()
        {

            var apiInstance = new TracksApi();
            var raceId = 56;  // int? | Unique race identifier. If not provided, the most current reading for each sensor will be returned. (optional) 

            try
            {
                // Retrieves track surface temperature readings from trackside sensors.
                Collection&lt;TrackTemp&gt; result = apiInstance.TracksTempGet(raceId);
                Debug.WriteLine(result);
            }
            catch (Exception e)
            {
                Debug.Print("Exception when calling TracksApi.TracksTempGet: " + e.Message );
            }
        }
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **raceId** | **int?**| Unique race identifier. If not provided, the most current reading for each sensor will be returned. | [optional] 

### Return type

[**Collection<TrackTemp>**](TrackTemp.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

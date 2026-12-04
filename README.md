# NASCAR.Data.Client - the C# library for the NASCAR.Data.API


- API version: 1.0
- SDK version: 1.0.0

<a name="frameworks-supported"></a>
## Frameworks supported
- .NET 4.0 or later
- Windows Phone 7.1 (Mango)

<a name="dependencies"></a>
## Dependencies
- [RestSharp](https://www.nuget.org/packages/RestSharp) - 105.1.0 or later
- [Json.NET](https://www.nuget.org/packages/Newtonsoft.Json/) - 7.0.0 or later
- [JsonSubTypes](https://www.nuget.org/packages/JsonSubTypes/) - 1.2.0 or later

The DLLs included in the package may not be the latest version. We recommend using [NuGet](https://docs.nuget.org/consume/installing-nuget) to obtain the latest version of the packages:
```
Install-Package RestSharp
Install-Package Newtonsoft.Json
Install-Package JsonSubTypes
```

NOTE: RestSharp versions greater than 105.1.0 have a bug which causes file uploads to fail. See [RestSharp#742](https://github.com/restsharp/RestSharp/issues/742)

<a name="installation"></a>
## Installation
Run the following command to generate the DLL
- [Mac/Linux] `/bin/sh build.sh`
- [Windows] `build.bat`

Then include the DLL (under the `bin` folder) in the C# project, and use the namespaces:
```csharp
using NASCAR.Data.Client.Api;
using NASCAR.Data.Client.Client;
using NASCAR.Data.Client.Model;
```

<a name="getting-started"></a>
## Getting Started

```csharp
using NASCAR.Data.Client.Api;
using NASCAR.Data.Client.Client;
using NASCAR.Data.Client.Model;
using System;
using System.Collections.ObjectModel;
using System.Linq;

namespace NASCAR.Data.Client.Example
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Configuration _config = new Configuration()
            {
                AccessToken = "..."
            };

            CompanyApi _companies = new CompanyApi(_config);
            DriverApi _drivers = new DriverApi(_config);

            Collection<Company> companyResult = _companies.FindCompany("NASCAR");
            Collection<Driver> driverResult = _drivers.BySeason(season: 2023, seriesId: 1);


            Console.WriteLine("Found " + companyResult.Count() + " companies.");
            Console.WriteLine("Found " + driverResult.Count() + " drivers.");
            Console.ReadLine();
        }
    }
}
```

<a name="documentation-for-api-endpoints"></a>

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to */api*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AccountApi* | [**AccountRefreshTokenGet**](docs/AccountApi.md#accountrefreshtokenget) | **GET** /account/refresh-token | Refreshes an expired authentication token using a refresh token.
*CompanyApi* | [**CompanyGet**](docs/CompanyApi.md#companyget) | **GET** /company | Retrieves a single company by ID.
*CompanyApi* | [**CompanySearchGet**](docs/CompanyApi.md#companysearchget) | **GET** /company/search | Searches for companies by name or keyword.
*DriverApi* | [**DriverGet**](docs/DriverApi.md#driverget) | **GET** /driver | Retrieves a single driver by driver ID.
*DriverApi* | [**DriverSeasonFinishesGet**](docs/DriverApi.md#driverseasonfinishesget) | **GET** /driver/season-finishes | Lists season finish results for a specific driver within a series and season.
*DriverApi* | [**DriverSeasonGet**](docs/DriverApi.md#driverseasonget) | **GET** /driver/season | Lists all drivers for a given series and race season.
*DriverSummaryApi* | [**DriverSummaryGet**](docs/DriverSummaryApi.md#driversummaryget) | **GET** /driver-summary | Returns a summary of a driver's performance for a given series and season, including statistics such as wins, top 5s, top 10s, poles, and more.
*ERDPApi* | [**ErdpTopicsGet**](docs/ERDPApi.md#erdptopicsget) | **GET** /erdp/topics | Get a users erdp topics.
*HealthApi* | [**HealthJobsGet**](docs/HealthApi.md#healthjobsget) | **GET** /health/jobs | Returns time-series run metrics for every registered recurring ETL job: fixed  fields (current status, cron, staleness) appear once per job, with a TimeSeries  array of per-minute buckets within the requested window for plotting cadence,  latency, and drift trends over time.
*InspectionsApi* | [**InspectionsAimIdGet**](docs/InspectionsApi.md#inspectionsaimidget) | **GET** /inspections/aim/{id} | For use by the AIM system
*InspectionsApi* | [**InspectionsDeviceNumbersGet**](docs/InspectionsApi.md#inspectionsdevicenumbersget) | **GET** /inspections/device-numbers | For use by the MLS system
*InspectionsApi* | [**InspectionsIdrGet**](docs/InspectionsApi.md#inspectionsidrget) | **GET** /inspections/idr | For use by the AIM system
*InspectionsApi* | [**InspectionsOssGet**](docs/InspectionsApi.md#inspectionsossget) | **GET** /inspections/oss | Retrieves a list of OSS scans for a specific race.
*InspectionsApi* | [**InspectionsSubmissionsTechniqueGet**](docs/InspectionsApi.md#inspectionssubmissionstechniqueget) | **GET** /inspections/submissions/technique | For use by Technique chassis builders to track submissions
*InspectionsApi* | [**InspectionsVehicleWeightsGet**](docs/InspectionsApi.md#inspectionsvehicleweightsget) | **GET** /inspections/vehicle-weights | Retrieves a list of vehicle weights for a specific race.
*JournalFilesApi* | [**JournalGet**](docs/JournalFilesApi.md#journalget) | **GET** /journal | 
*OpticalTrackingApi* | [**OpticalTrackingUtmOffsetsGet**](docs/OpticalTrackingApi.md#opticaltrackingutmoffsetsget) | **GET** /optical-tracking/utm-offsets | 
*PointsApi* | [**PointsDriverPointsGet**](docs/PointsApi.md#pointsdriverpointsget) | **GET** /points/driver-points | Retrieves driver points for a specific race.
*PointsApi* | [**PointsManufacturerPointsGet**](docs/PointsApi.md#pointsmanufacturerpointsget) | **GET** /points/manufacturer-points | Retrieves manufacturer points for a specific season, series, and optionally a specific race.
*PointsApi* | [**PointsOwnerPointsGet**](docs/PointsApi.md#pointsownerpointsget) | **GET** /points/owner-points | Retrieves owner points for a specific race.
*RaceApi* | [**RaceCautionsGet**](docs/RaceApi.md#racecautionsget) | **GET** /race/cautions | Retrieves a list of cautions for a given race.
*RaceApi* | [**RaceDisciplineUpdatesGet**](docs/RaceApi.md#racedisciplineupdatesget) | **GET** /race/discipline-updates | Retrieves a list of discipline updates for a given race.
*RaceApi* | [**RaceEntriesGet**](docs/RaceApi.md#raceentriesget) | **GET** /race/entries | Retrieves a list of entries for a given race.
*RaceApi* | [**RaceEntryGet**](docs/RaceApi.md#raceentryget) | **GET** /race/entry | Retrieves the details of a race entry.
*RaceApi* | [**RaceFastestLapsGet**](docs/RaceApi.md#racefastestlapsget) | **GET** /race/fastest-laps | Retrieves the fastest lap information for a specified race.
*RaceApi* | [**RaceGet**](docs/RaceApi.md#raceget) | **GET** /race | Retrieves detailed information for a given race.
*RaceApi* | [**RaceInfractionsGet**](docs/RaceApi.md#raceinfractionsget) | **GET** /race/infractions | Retrieves a list of infractions for a given race.
*RaceApi* | [**RaceLapChartGet**](docs/RaceApi.md#racelapchartget) | **GET** /race/lap-chart | Retrieves lap by lap driver information for a specified race.
*RaceApi* | [**RaceLapLeadersGet**](docs/RaceApi.md#racelapleadersget) | **GET** /race/lap-leaders | Retrieves a list of lap leaders for a given race.
*RaceApi* | [**RaceLiveSessionGet**](docs/RaceApi.md#racelivesessionget) | **GET** /race/live-session | Retrieves the active run session information.
*RaceApi* | [**RaceLookupGet**](docs/RaceApi.md#racelookupget) | **GET** /race/lookup | Retrieves a list of race details based on historic race ID or a date range.
*RaceApi* | [**RaceLoopStatsGet**](docs/RaceApi.md#raceloopstatsget) | **GET** /race/loop-stats | 
*RaceApi* | [**RacePitstopsGet**](docs/RaceApi.md#racepitstopsget) | **GET** /race/pitstops | Retrieves a list of pit stops for a given race.
*RaceApi* | [**RacePracticeResultsGet**](docs/RaceApi.md#racepracticeresultsget) | **GET** /race/practice-results | Retrieves practice run results for a given race.
*RaceApi* | [**RaceQualifyingResultsGet**](docs/RaceApi.md#racequalifyingresultsget) | **GET** /race/qualifying-results | Retrieves qualifying run results for a given race.
*RaceApi* | [**RaceRaceResultsGet**](docs/RaceApi.md#raceraceresultsget) | **GET** /race/race-results | Retrieves the race results for a specified race
*RaceApi* | [**RaceReportGet**](docs/RaceApi.md#racereportget) | **GET** /race/report | 
*RaceApi* | [**RaceResultsGet**](docs/RaceApi.md#raceresultsget) | **GET** /race/results | Retrieves the run results for a specified race and timing run ID. Timing run ID corresponds to the different  timing runs within a race.
*RaceApi* | [**RaceRostersGet**](docs/RaceApi.md#racerostersget) | **GET** /race/rosters | Retrieves the team rosters for a specified race.
*RaceApi* | [**RaceSeasonGet**](docs/RaceApi.md#raceseasonget) | **GET** /race/season | Retrieves races for a specified season and series.
*RaceApi* | [**RaceStageResultsGet**](docs/RaceApi.md#racestageresultsget) | **GET** /race/stage-results | Retrieves a list of stage results for a specified race.
*RaceApi* | [**RaceStagesGet**](docs/RaceApi.md#racestagesget) | **GET** /race/stages | Retrieves the stage information for a specified race.
*RaceApi* | [**RaceStartPositionsGet**](docs/RaceApi.md#racestartpositionsget) | **GET** /race/start-positions | Retrieves assigned starting positions from History, including when qualifying is canceled.
*RaceApi* | [**RaceStatReportsGet**](docs/RaceApi.md#racestatreportsget) | **GET** /race/stat-reports | 
*RaceApi* | [**RaceViewmodelGet**](docs/RaceApi.md#raceviewmodelget) | **GET** /race/viewmodel | Retrieves a comprehensive view model for a specified race.
*RaceApi* | [**RaceWeekendScheduleGet**](docs/RaceApi.md#raceweekendscheduleget) | **GET** /race/weekend-schedule | Retrieves the weekend schedule for a specified race.
*RaceWeekApi* | [**RaceWeekDetailsGet**](docs/RaceWeekApi.md#raceweekdetailsget) | **GET** /race-week/details | Retrieves details for a specific race week event given its unique identifier.
*RaceWeekApi* | [**RaceWeekLiveGet**](docs/RaceWeekApi.md#raceweekliveget) | **GET** /race-week/live | Retrieves a list of live race events
*RaceWeekApi* | [**RaceWeekSeasonGet**](docs/RaceWeekApi.md#raceweekseasonget) | **GET** /race-week/season | Retrieves all race week events for a given season, ordered by start date. This includes both past and upcoming events within the specified season.
*SeriesApi* | [**SeriesGet**](docs/SeriesApi.md#seriesget) | **GET** /series | Retrieves a list of all racing series, including their unique identifiers and names.
*SeriesApi* | [**SeriesSeasonGet**](docs/SeriesApi.md#seriesseasonget) | **GET** /series/season | 
*StatsApi* | [**StatsLapsGet**](docs/StatsApi.md#statslapsget) | **GET** /stats/laps | Retrieves a bounded page of per-passing lap statistics using optional filters.
*StatsApi* | [**StatsLoopStatsGet**](docs/StatsApi.md#statsloopstatsget) | **GET** /stats/loop-stats | Retrieves a list of driver loop statistics for a given race.
*StatsApi* | [**StatsRaceGet**](docs/StatsApi.md#statsraceget) | **GET** /stats/race | Retrieves a bounded page of driver race statistics using optional filters.
*StatsApi* | [**StatsReportGet**](docs/StatsApi.md#statsreportget) | **GET** /stats/report | Retrieves a specific statistical report file for a given key, which typically corresponds to a report path or identifier returned by /reports.
*StatsApi* | [**StatsReportsGet**](docs/StatsApi.md#statsreportsget) | **GET** /stats/reports | Retrieves a list of available statistical report paths for a given race.
*StatsApi* | [**StatsSeasonGet**](docs/StatsApi.md#statsseasonget) | **GET** /stats/season | Retrieves a list of driver season statistics for a given series and season.
*TracksApi* | [**TrackDetailsGet**](docs/TracksApi.md#trackdetailsget) | **GET** /track-details | Retrieves a track, including historical estimated seating capacity, postal code, street address, configuration, and paths, given its identifier from /tracks.
*TracksApi* | [**TracksGet**](docs/TracksApi.md#tracksget) | **GET** /tracks | Retrieves all API tracks in one response, including name, location, type, historical estimated seating capacity, postal code, and street address.
*TracksApi* | [**TracksTempGet**](docs/TracksApi.md#trackstempget) | **GET** /tracks/temp | Retrieves track surface temperature readings from trackside sensors.
*VehicleApi* | [**VehicleGet**](docs/VehicleApi.md#vehicleget) | **GET** /vehicle | Retrieves detailed information about a specific vehicle, including its finishes, given the vehicle's unique identifier.
*VehicleApi* | [**VehicleSeasonFinishesGet**](docs/VehicleApi.md#vehicleseasonfinishesget) | **GET** /vehicle/season-finishes | Retrieves a list of all finishes for a specific vehicle across an entire season, given the season, series, and vehicle number.
*VendorApi* | [**VendorConeCoordinatesPost**](docs/VendorApi.md#vendorconecoordinatespost) | **POST** /vendor/cone-coordinates | 
*VendorApi* | [**VendorCrlTestresultPost**](docs/VendorApi.md#vendorcrltestresultpost) | **POST** /vendor/crl_testresult | 
*VendorApi* | [**VendorTiresPost**](docs/VendorApi.md#vendortirespost) | **POST** /vendor/tires | 
*VendorApi* | [**VendorUtmOffsetsPost**](docs/VendorApi.md#vendorutmoffsetspost) | **POST** /vendor/utm_offsets | 
*VendorApi* | [**VendorWicketRequestPost**](docs/VendorApi.md#vendorwicketrequestpost) | **POST** /vendor/wicket_request | 

<a name="documentation-for-models"></a>
## Documentation for Models

 - [Model.ActiveRun](docs/ActiveRun.md)
 - [Model.AvailableReport](docs/AvailableReport.md)
 - [Model.AvailableReports](docs/AvailableReports.md)
 - [Model.Caution](docs/Caution.md)
 - [Model.ClientERDPDatapoint](docs/ClientERDPDatapoint.md)
 - [Model.ClientERDPSource](docs/ClientERDPSource.md)
 - [Model.ClientERDPTopic](docs/ClientERDPTopic.md)
 - [Model.Company](docs/Company.md)
 - [Model.ConeCoordinates](docs/ConeCoordinates.md)
 - [Model.ConeCoordinatesIngest](docs/ConeCoordinatesIngest.md)
 - [Model.ConeCoordinatesListETLSaveResult](docs/ConeCoordinatesListETLSaveResult.md)
 - [Model.Coordinate](docs/Coordinate.md)
 - [Model.CrlFormFoxResult](docs/CrlFormFoxResult.md)
 - [Model.DisciplineUpdate](docs/DisciplineUpdate.md)
 - [Model.Driver](docs/Driver.md)
 - [Model.DriverPointsSlim](docs/DriverPointsSlim.md)
 - [Model.DriverPointsView](docs/DriverPointsView.md)
 - [Model.DriverSummary](docs/DriverSummary.md)
 - [Model.DriverSummaryByPrincipalRaceID](docs/DriverSummaryByPrincipalRaceID.md)
 - [Model.DriverSummaryBySeason](docs/DriverSummaryBySeason.md)
 - [Model.DriverSummaryByTrack](docs/DriverSummaryByTrack.md)
 - [Model.DriverSummaryByTrackType](docs/DriverSummaryByTrackType.md)
 - [Model.FastestLapAwards](docs/FastestLapAwards.md)
 - [Model.FastestLapResult](docs/FastestLapResult.md)
 - [Model.Flag](docs/Flag.md)
 - [Model.InspectionResult](docs/InspectionResult.md)
 - [Model.JobHealthMetric](docs/JobHealthMetric.md)
 - [Model.JobMetricPointDto](docs/JobMetricPointDto.md)
 - [Model.LapChart](docs/LapChart.md)
 - [Model.LapChartResult](docs/LapChartResult.md)
 - [Model.LapLeader](docs/LapLeader.md)
 - [Model.LapStat](docs/LapStat.md)
 - [Model.LapStatStatsPage](docs/LapStatStatsPage.md)
 - [Model.LoopStat](docs/LoopStat.md)
 - [Model.ManufacturerPoint](docs/ManufacturerPoint.md)
 - [Model.OSSScan](docs/OSSScan.md)
 - [Model.OpticalTrackingUTMOffset](docs/OpticalTrackingUTMOffset.md)
 - [Model.OpticalTrackingUTMOffsetListETLSaveResult](docs/OpticalTrackingUTMOffsetListETLSaveResult.md)
 - [Model.OwnerPoints](docs/OwnerPoints.md)
 - [Model.OwnerPointsView](docs/OwnerPointsView.md)
 - [Model.PitCrew](docs/PitCrew.md)
 - [Model.PitPath](docs/PitPath.md)
 - [Model.Pitstop](docs/Pitstop.md)
 - [Model.PracticeResult](docs/PracticeResult.md)
 - [Model.PracticeRunResults](docs/PracticeRunResults.md)
 - [Model.ProblemDetails](docs/ProblemDetails.md)
 - [Model.QualifyingResult](docs/QualifyingResult.md)
 - [Model.QualifyingRunResults](docs/QualifyingRunResults.md)
 - [Model.Race](docs/Race.md)
 - [Model.RaceDetails](docs/RaceDetails.md)
 - [Model.RaceInfraction](docs/RaceInfraction.md)
 - [Model.RaceResult](docs/RaceResult.md)
 - [Model.RaceResultSummary](docs/RaceResultSummary.md)
 - [Model.RaceRunResults](docs/RaceRunResults.md)
 - [Model.RaceStat](docs/RaceStat.md)
 - [Model.RaceStatStatsPage](docs/RaceStatStatsPage.md)
 - [Model.RaceViewModel](docs/RaceViewModel.md)
 - [Model.RaceWeek](docs/RaceWeek.md)
 - [Model.RaceWeekDetails](docs/RaceWeekDetails.md)
 - [Model.RepairSubmission](docs/RepairSubmission.md)
 - [Model.Result](docs/Result.md)
 - [Model.RosterMember](docs/RosterMember.md)
 - [Model.RunDetails](docs/RunDetails.md)
 - [Model.RunEntry](docs/RunEntry.md)
 - [Model.RunResult](docs/RunResult.md)
 - [Model.RunResults](docs/RunResults.md)
 - [Model.RunState](docs/RunState.md)
 - [Model.RunType](docs/RunType.md)
 - [Model.SeasonSeries](docs/SeasonSeries.md)
 - [Model.SeasonStat](docs/SeasonStat.md)
 - [Model.Series](docs/Series.md)
 - [Model.Stage](docs/Stage.md)
 - [Model.StageResult](docs/StageResult.md)
 - [Model.StageRunResults](docs/StageRunResults.md)
 - [Model.StartPosition](docs/StartPosition.md)
 - [Model.Status](docs/Status.md)
 - [Model.TeamRoster](docs/TeamRoster.md)
 - [Model.Tire](docs/Tire.md)
 - [Model.TireListETLSaveResult](docs/TireListETLSaveResult.md)
 - [Model.TokenResponse](docs/TokenResponse.md)
 - [Model.Track](docs/Track.md)
 - [Model.TrackConfiguration](docs/TrackConfiguration.md)
 - [Model.TrackDetails](docs/TrackDetails.md)
 - [Model.TrackPath](docs/TrackPath.md)
 - [Model.TrackTemp](docs/TrackTemp.md)
 - [Model.ValidationProblemDetails](docs/ValidationProblemDetails.md)
 - [Model.VehicleDetails](docs/VehicleDetails.md)
 - [Model.VehicleWeight](docs/VehicleWeight.md)
 - [Model.WeekendSchedule](docs/WeekendSchedule.md)
 - [Model.WicketAccountIds](docs/WicketAccountIds.md)
 - [Model.WicketRequest](docs/WicketRequest.md)
 - [Model.WicketResponse](docs/WicketResponse.md)

<a name="documentation-for-authorization"></a>
## Documentation for Authorization

<a name="Bearer"></a>
### Bearer

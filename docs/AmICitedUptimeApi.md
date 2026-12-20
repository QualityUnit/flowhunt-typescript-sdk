# AmICitedUptimeApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**acknowledgeHeartbeatIncident**](#acknowledgeheartbeatincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id}/acknowledge | Acknowledge Heartbeat Incident|
|[**acknowledgeUptimeIncident**](#acknowledgeuptimeincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id}/acknowledge | Acknowledge Uptime Incident|
|[**createHeartbeatMonitor**](#createheartbeatmonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats | Create Heartbeat Monitor|
|[**createMaintenanceWindow**](#createmaintenancewindow) | **POST** /v2/amicited/uptime/maintenance-windows | Create Maintenance Window|
|[**createUptimeMonitor**](#createuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors | Create Uptime Monitor|
|[**deleteHeartbeatMonitor**](#deleteheartbeatmonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Delete Heartbeat Monitor|
|[**deleteMaintenanceWindow**](#deletemaintenancewindow) | **DELETE** /v2/amicited/uptime/maintenance-windows/{window_id} | Delete Maintenance Window|
|[**deleteUptimeMonitor**](#deleteuptimemonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Delete Uptime Monitor|
|[**enableHeartbeatBadge**](#enableheartbeatbadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Enable Heartbeat Badge|
|[**enableUptimeBadge**](#enableuptimebadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Enable Uptime Badge|
|[**getDomainUptimeIncidents**](#getdomainuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/incidents | Get Domain Uptime Incidents|
|[**getHeartbeatDaily**](#getheartbeatdaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/daily | Get Heartbeat Daily|
|[**getHeartbeatIncidents**](#getheartbeatincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents | Get Heartbeat Incidents|
|[**getHeartbeatIntraday**](#getheartbeatintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/intraday | Get Heartbeat Intraday|
|[**getHeartbeatMonitor**](#getheartbeatmonitor) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Get Heartbeat Monitor|
|[**getPublicUptimeBadge**](#getpublicuptimebadge) | **GET** /v2/public/amicited/uptime/badge/{badge_token}.svg | Get Public Uptime Badge|
|[**getPublicUptimeChart24h**](#getpublicuptimechart24h) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-24h.svg | Get Public Uptime Chart 24H|
|[**getPublicUptimeChart90d**](#getpublicuptimechart90d) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-90d.svg | Get Public Uptime Chart 90D|
|[**getUptimeCheckCounts**](#getuptimecheckcounts) | **GET** /v2/amicited/domains/{domain_id}/uptime/check-counts | Get Uptime Check Counts|
|[**getUptimeDaily**](#getuptimedaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/daily | Get Uptime Daily|
|[**getUptimeIncidents**](#getuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents | Get Uptime Incidents|
|[**getUptimeIntraday**](#getuptimeintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/intraday | Get Uptime Intraday|
|[**getUptimeRecentChecks**](#getuptimerecentchecks) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/checks | Get Uptime Recent Checks|
|[**getUptimeSlaReport**](#getuptimeslareport) | **GET** /v2/amicited/uptime/sla-report | Get Uptime Sla Report|
|[**getUptimeSummary**](#getuptimesummary) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/summary | Get Uptime Summary|
|[**getUptimeTechnicalHealth**](#getuptimetechnicalhealth) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/health | Get Uptime Technical Health|
|[**getUptimeTimeseries**](#getuptimetimeseries) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/timeseries | Get Uptime Timeseries|
|[**heartbeatBadgeChart24h**](#heartbeatbadgechart24h) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-24h.svg | Heartbeat Badge Chart 24H|
|[**heartbeatBadgeChart90d**](#heartbeatbadgechart90d) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-90d.svg | Heartbeat Badge Chart 90D|
|[**heartbeatBadgeWidget**](#heartbeatbadgewidget) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/widget.svg | Heartbeat Badge Widget|
|[**heartbeatChart24h**](#heartbeatchart24h) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-24h.svg | Heartbeat Chart 24H|
|[**heartbeatChart90d**](#heartbeatchart90d) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-90d.svg | Heartbeat Chart 90D|
|[**heartbeatPixel**](#heartbeatpixel) | **GET** /v2/amicited/heartbeat/{ping_token}/pixel.gif | Heartbeat Pixel|
|[**heartbeatWidget**](#heartbeatwidget) | **GET** /v2/amicited/heartbeat/{ping_token}/widget.svg | Heartbeat Widget|
|[**listHeartbeatMonitors**](#listheartbeatmonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats | List Heartbeat Monitors|
|[**listMaintenanceWindows**](#listmaintenancewindows) | **GET** /v2/amicited/uptime/maintenance-windows | List Maintenance Windows|
|[**listUptimeMonitors**](#listuptimemonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors | List Uptime Monitors|
|[**pauseUptimeMonitor**](#pauseuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/pause | Pause Uptime Monitor|
|[**pingHeartbeatGet**](#pingheartbeatget) | **GET** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Get|
|[**pingHeartbeatPost**](#pingheartbeatpost) | **POST** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Post|
|[**resetHeartbeatToken**](#resetheartbeattoken) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/reset-token | Reset Heartbeat Token|
|[**resumeUptimeMonitor**](#resumeuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/resume | Resume Uptime Monitor|
|[**revokeHeartbeatBadge**](#revokeheartbeatbadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Revoke Heartbeat Badge|
|[**revokeUptimeBadge**](#revokeuptimebadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Revoke Uptime Badge|
|[**setHeartbeatIncidentComment**](#setheartbeatincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id} | Set Heartbeat Incident Comment|
|[**setUptimeIncidentComment**](#setuptimeincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id} | Set Uptime Incident Comment|
|[**testUptimeAlertChannel**](#testuptimealertchannel) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/alert-channels/test | Test Uptime Alert Channel|
|[**unsubscribeUptimeAlerts**](#unsubscribeuptimealerts) | **GET** /v2/amicited/uptime/unsubscribe | Unsubscribe Uptime Alerts|
|[**updateHeartbeatMonitor**](#updateheartbeatmonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Update Heartbeat Monitor|
|[**updateMaintenanceWindow**](#updatemaintenancewindow) | **PATCH** /v2/amicited/uptime/maintenance-windows/{window_id} | Update Maintenance Window|
|[**updateUptimeMonitor**](#updateuptimemonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Update Uptime Monitor|

# **acknowledgeHeartbeatIncident**
> Completed acknowledgeHeartbeatIncident()

Acknowledge a heartbeat incident so repeat alerts stop.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let incidentId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.acknowledgeHeartbeatIncident(
    domainId,
    heartbeatId,
    incidentId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **incidentId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **acknowledgeUptimeIncident**
> Completed acknowledgeUptimeIncident()

Acknowledge an incident so repeat alerts stop.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let incidentId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.acknowledgeUptimeIncident(
    domainId,
    monitorId,
    incidentId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **incidentId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createHeartbeatMonitor**
> UptimeHeartbeatSchema createHeartbeatMonitor(uptimeHeartbeatCreateRequest)

Create a heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeHeartbeatCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeHeartbeatCreateRequest: UptimeHeartbeatCreateRequest; //

const { status, data } = await apiInstance.createHeartbeatMonitor(
    domainId,
    workspaceId,
    uptimeHeartbeatCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeHeartbeatCreateRequest** | **UptimeHeartbeatCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createMaintenanceWindow**
> UptimeMaintenanceWindowSchema createMaintenanceWindow(uptimeMaintenanceWindowCreateRequest)

Create an uptime maintenance window.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeMaintenanceWindowCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let uptimeMaintenanceWindowCreateRequest: UptimeMaintenanceWindowCreateRequest; //

const { status, data } = await apiInstance.createMaintenanceWindow(
    workspaceId,
    uptimeMaintenanceWindowCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeMaintenanceWindowCreateRequest** | **UptimeMaintenanceWindowCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMaintenanceWindowSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createUptimeMonitor**
> UptimeMonitorSchema createUptimeMonitor(uptimeMonitorCreateRequest)

Create a homepage or arbitrary-URL monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeMonitorCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeMonitorCreateRequest: UptimeMonitorCreateRequest; //

const { status, data } = await apiInstance.createUptimeMonitor(
    domainId,
    workspaceId,
    uptimeMonitorCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeMonitorCreateRequest** | **UptimeMonitorCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMonitorSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteHeartbeatMonitor**
> Completed deleteHeartbeatMonitor()

Delete a heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteHeartbeatMonitor(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteMaintenanceWindow**
> Completed deleteMaintenanceWindow()

Delete an uptime maintenance window.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let windowId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteMaintenanceWindow(
    windowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **windowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteUptimeMonitor**
> Completed deleteUptimeMonitor()

Delete a monitor row.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteUptimeMonitor(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enableHeartbeatBadge**
> UptimeHeartbeatSchema enableHeartbeatBadge()

Enable the read-only public badge token for a heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.enableHeartbeatBadge(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enableUptimeBadge**
> UptimeBadgeResponse enableUptimeBadge()

Enable and return the public uptime badge URL for a monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.enableUptimeBadge(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeBadgeResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getDomainUptimeIncidents**
> UptimeIncidentsResponse getDomainUptimeIncidents()

Every incident across the domain\'s monitors, most recent first.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let beforeStartedAt: string; // (optional) (default to undefined)
let beforeIncidentId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getDomainUptimeIncidents(
    domainId,
    workspaceId,
    limit,
    beforeStartedAt,
    beforeIncidentId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **beforeStartedAt** | [**string**] |  | (optional) defaults to undefined|
| **beforeIncidentId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**UptimeIncidentsResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHeartbeatDaily**
> UptimeDailyStatusResponse getHeartbeatDaily()

The 90-day heartbeat availability bar.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getHeartbeatDaily(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeDailyStatusResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHeartbeatIncidents**
> UptimeIncidentsResponse getHeartbeatIncidents()

Return a heartbeat monitor\'s incident timeline.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let beforeStartedAt: string; // (optional) (default to undefined)
let beforeIncidentId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getHeartbeatIncidents(
    domainId,
    heartbeatId,
    workspaceId,
    limit,
    beforeStartedAt,
    beforeIncidentId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **beforeStartedAt** | [**string**] |  | (optional) defaults to undefined|
| **beforeIncidentId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**UptimeIncidentsResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHeartbeatIntraday**
> UptimeIntradayStatusResponse getHeartbeatIntraday()

The 24h heartbeat availability bar (15-minute cells).

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getHeartbeatIntraday(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeIntradayStatusResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHeartbeatMonitor**
> UptimeHeartbeatSchema getHeartbeatMonitor()

Return one heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getHeartbeatMonitor(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPublicUptimeBadge**
> getPublicUptimeBadge()

Return a public SVG uptime badge for an opaque monitor token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.getPublicUptimeBadge(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPublicUptimeChart24h**
> getPublicUptimeChart24h()

Return a public 24h availability bar SVG for an opaque monitor token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.getPublicUptimeChart24h(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPublicUptimeChart90d**
> getPublicUptimeChart90d()

Return a public 90-day availability bar SVG for an opaque monitor token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.getPublicUptimeChart90d(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeCheckCounts**
> UptimeCheckCountsResponse getUptimeCheckCounts()

Per-monitor check counts over the last 24h for the domain.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeCheckCounts(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeCheckCountsResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeDaily**
> UptimeDailyStatusResponse getUptimeDaily()

The 90-day availability bar.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeDaily(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeDailyStatusResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeIncidents**
> UptimeIncidentsResponse getUptimeIncidents()

A monitor\'s incident timeline, most recent first.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let beforeStartedAt: string; // (optional) (default to undefined)
let beforeIncidentId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getUptimeIncidents(
    domainId,
    monitorId,
    workspaceId,
    limit,
    beforeStartedAt,
    beforeIncidentId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **beforeStartedAt** | [**string**] |  | (optional) defaults to undefined|
| **beforeIncidentId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**UptimeIncidentsResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeIntraday**
> UptimeIntradayStatusResponse getUptimeIntraday()

The 24h availability bar (15-minute cells).

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeIntraday(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeIntradayStatusResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeRecentChecks**
> RecentChecksResponse getUptimeRecentChecks()

A filtered, paginated page of individual checks, newest first.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 20)
let offset: number; // (optional) (default to 0)
let status: string; //up / degraded / down / blocked (optional) (default to undefined)
let minResponseBytes: number; // (optional) (default to undefined)
let since: string; //ISO lower bound (optional) (default to undefined)
let until: string; //ISO upper bound (optional) (default to undefined)

const { status, data } = await apiInstance.getUptimeRecentChecks(
    domainId,
    monitorId,
    workspaceId,
    limit,
    offset,
    status,
    minResponseBytes,
    since,
    until
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 20|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **status** | [**string**] | up / degraded / down / blocked | (optional) defaults to undefined|
| **minResponseBytes** | [**number**] |  | (optional) defaults to undefined|
| **since** | [**string**] | ISO lower bound | (optional) defaults to undefined|
| **until** | [**string**] | ISO upper bound | (optional) defaults to undefined|


### Return type

**RecentChecksResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeSlaReport**
> UptimeSlaReportResponse getUptimeSlaReport()

Return a monthly SLA report for every monitor in a domain.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let month: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeSlaReport(
    domainId,
    month,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **month** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeSlaReportResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeSummary**
> UptimeSummariesResponse getUptimeSummary()

Uptime summaries for the standard windows (24h / 7d / 30d / 90d).

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeSummary(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeSummariesResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeTechnicalHealth**
> TechnicalHealthResponse getUptimeTechnicalHealth()

The monitor\'s latest SSL / DNS / domain-registration snapshot.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUptimeTechnicalHealth(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**TechnicalHealthResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUptimeTimeseries**
> UptimeTimeseriesResponse getUptimeTimeseries()

Availability + response-time chart series over the window.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let days: number; //Look-back window in days (optional) (default to 7)

const { status, data } = await apiInstance.getUptimeTimeseries(
    domainId,
    monitorId,
    workspaceId,
    days
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **days** | [**number**] | Look-back window in days | (optional) defaults to 7|


### Return type

**UptimeTimeseriesResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatBadgeChart24h**
> heartbeatBadgeChart24h()

Return a cacheable 24h availability bar SVG resolved by the badge token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatBadgeChart24h(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatBadgeChart90d**
> heartbeatBadgeChart90d()

Return a cacheable 90-day availability bar SVG resolved by the badge token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatBadgeChart90d(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatBadgeWidget**
> heartbeatBadgeWidget()

Return a cacheable public SVG status badge resolved by the read-only badge token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let badgeToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatBadgeWidget(
    badgeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **badgeToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatChart24h**
> heartbeatChart24h()

Return a cacheable 24h availability bar SVG for a heartbeat.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatChart24h(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatChart90d**
> heartbeatChart90d()

Return a cacheable 90-day availability bar SVG for a heartbeat.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatChart90d(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatPixel**
> heartbeatPixel()

Record a public ping and return a cacheable transparent pixel.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatPixel(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **heartbeatWidget**
> heartbeatWidget()

Return a cacheable public SVG badge for a heartbeat status.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.heartbeatWidget(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listHeartbeatMonitors**
> UptimeHeartbeatListResponse listHeartbeatMonitors()

Return the heartbeat monitors configured for the domain.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listHeartbeatMonitors(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatListResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listMaintenanceWindows**
> UptimeMaintenanceWindowListResponse listMaintenanceWindows()

Return uptime maintenance windows configured for the workspace.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listMaintenanceWindows(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMaintenanceWindowListResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listUptimeMonitors**
> UptimeMonitorListResponse listUptimeMonitors()

Return the uptime monitors configured for the domain.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listUptimeMonitors(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMonitorListResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pauseUptimeMonitor**
> UptimeMonitorSchema pauseUptimeMonitor()

Pause a monitor (checks stop; history is retained).

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.pauseUptimeMonitor(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMonitorSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pingHeartbeatGet**
> any pingHeartbeatGet()

Record a free public heartbeat ping via GET.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.pingHeartbeatGet(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **pingHeartbeatPost**
> any pingHeartbeatPost()

Record a free public heartbeat ping via POST.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let pingToken: string; // (default to undefined)

const { status, data } = await apiInstance.pingHeartbeatPost(
    pingToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pingToken** | [**string**] |  | defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resetHeartbeatToken**
> UptimeHeartbeatSchema resetHeartbeatToken()

Regenerate a heartbeat monitor\'s public ping token.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.resetHeartbeatToken(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resumeUptimeMonitor**
> UptimeMonitorSchema resumeUptimeMonitor()

Resume a paused monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.resumeUptimeMonitor(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMonitorSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeHeartbeatBadge**
> UptimeHeartbeatSchema revokeHeartbeatBadge()

Revoke the public badge token of a heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.revokeHeartbeatBadge(
    domainId,
    heartbeatId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **revokeUptimeBadge**
> Completed revokeUptimeBadge()

Revoke the public uptime badge token for a monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.revokeUptimeBadge(
    domainId,
    monitorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setHeartbeatIncidentComment**
> Completed setHeartbeatIncidentComment(uptimeIncidentCommentRequest)

Set (or clear) the user\'s note on a heartbeat incident.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeIncidentCommentRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let incidentId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeIncidentCommentRequest: UptimeIncidentCommentRequest; //

const { status, data } = await apiInstance.setHeartbeatIncidentComment(
    domainId,
    heartbeatId,
    incidentId,
    workspaceId,
    uptimeIncidentCommentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeIncidentCommentRequest** | **UptimeIncidentCommentRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **incidentId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setUptimeIncidentComment**
> Completed setUptimeIncidentComment(uptimeIncidentCommentRequest)

Set (or clear) the user\'s comment on an incident.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeIncidentCommentRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let incidentId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeIncidentCommentRequest: UptimeIncidentCommentRequest; //

const { status, data } = await apiInstance.setUptimeIncidentComment(
    domainId,
    monitorId,
    incidentId,
    workspaceId,
    uptimeIncidentCommentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeIncidentCommentRequest** | **UptimeIncidentCommentRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **incidentId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **testUptimeAlertChannel**
> Completed testUptimeAlertChannel(uptimeAlertChannelTestRequest)

Send one unsaved test notification to an alert channel.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeAlertChannelTestRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeAlertChannelTestRequest: UptimeAlertChannelTestRequest; //

const { status, data } = await apiInstance.testUptimeAlertChannel(
    domainId,
    monitorId,
    workspaceId,
    uptimeAlertChannelTestRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeAlertChannelTestRequest** | **UptimeAlertChannelTestRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unsubscribeUptimeAlerts**
> string unsubscribeUptimeAlerts()

Unsubscribe a recipient from a monitor\'s alerts (from the email footer).

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let token: string; //Signed unsubscribe token (default to undefined)

const { status, data } = await apiInstance.unsubscribeUptimeAlerts(
    token
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] | Signed unsubscribe token | defaults to undefined|


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateHeartbeatMonitor**
> UptimeHeartbeatSchema updateHeartbeatMonitor(uptimeHeartbeatUpdateRequest)

Update a heartbeat monitor.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeHeartbeatUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let heartbeatId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeHeartbeatUpdateRequest: UptimeHeartbeatUpdateRequest; //

const { status, data } = await apiInstance.updateHeartbeatMonitor(
    domainId,
    heartbeatId,
    workspaceId,
    uptimeHeartbeatUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeHeartbeatUpdateRequest** | **UptimeHeartbeatUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **heartbeatId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeHeartbeatSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateMaintenanceWindow**
> UptimeMaintenanceWindowSchema updateMaintenanceWindow(uptimeMaintenanceWindowUpdateRequest)

Update an uptime maintenance window.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeMaintenanceWindowUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let windowId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeMaintenanceWindowUpdateRequest: UptimeMaintenanceWindowUpdateRequest; //

const { status, data } = await apiInstance.updateMaintenanceWindow(
    windowId,
    workspaceId,
    uptimeMaintenanceWindowUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeMaintenanceWindowUpdateRequest** | **UptimeMaintenanceWindowUpdateRequest**|  | |
| **windowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMaintenanceWindowSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateUptimeMonitor**
> UptimeMonitorSchema updateUptimeMonitor(uptimeMonitorUpdateRequest)

Mutate a monitor\'s configuration fields.

### Example

```typescript
import {
    AmICitedUptimeApi,
    Configuration,
    UptimeMonitorUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUptimeApi(configuration);

let domainId: string; // (default to undefined)
let monitorId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let uptimeMonitorUpdateRequest: UptimeMonitorUpdateRequest; //

const { status, data } = await apiInstance.updateUptimeMonitor(
    domainId,
    monitorId,
    workspaceId,
    uptimeMonitorUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uptimeMonitorUpdateRequest** | **UptimeMonitorUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **monitorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**UptimeMonitorSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


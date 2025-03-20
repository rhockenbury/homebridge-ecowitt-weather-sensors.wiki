> :information\_source: If you need additional help with setting threshold triggers, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).

## Overview 

Some properties from the data report are not able to be represented using [HomeKit-native service types](https://developers.homebridge.io/#/service/AccessCode) because there is no analogous counterpart in HomeKit (wind, rain, UV, etc). They are instead represented through the Motion Sensor service type. Custom characteristics (like "value") are created on the Motion Sensor service to represent the numeric value of the data property along with the user-defined units. This is a stopgap until HomeKit expands their supported service types.

In addition, the plugin allows the user to configure when the Motion Sensor will trigger (Motion Detected) by specifying thresholds that are compared against the value of the data property.  These "threshold triggers" can then be used to trigger automations based on the data property values.

> :warning: **Please note that custom characteristics on HomeKit services are not visible on the HomeKit app. For full functionality, third-party apps such as [Eve](https://www.evehome.com/en-us/eve-app), [Controller for HomeKit](https://controllerforhomekit.com/) or [Home+](https://apps.apple.com/us/app/home-6/id995994352) are recommended as these apps do show custom characteristics.  For users only using the HomeKit app, the "threshold triggers" for the Motion Sensor services will work, but the additional information ("value") presented through custom characteristics is not accessible.**

The table below shows the the mapping between data property and the service type (how it's represented in HomeKit). The HomeKit-native service type is used whenever possible, and the Motion Sensor service is used for all other cases. The [Supported Devices](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors#supported-devices) section of the `README` shows the data properties available for each device.

| Data Property | Service Type |
| -------- | ------- |
| `windDirection`<br>`windSpeed`<br/>`windGustSpeed`<br/>`windMaxDailySpeed` | Motion Sensor |
|`rainRate`<br/>`rainEventTotal`<br/>`rainHourlyTotal`<br/>`rainDailyTotal`<br/>`rainWeeklyTotal`<br/>`rainMonthlyTotal`<br/>`rainYearlyTotal` | Motion Sensor |
| `solarRadiation` | Light Sensor |
| `uvIndex` | Motion Sensor | 
| `temperature`<br/>`indoorTemperature` | Temperature Sensor | 
| `humidity`<br/>`indoorHumidity` | Humidity Sensor |
| `soilMoisture` | Humidity Sensor | 
| `leafWetness` | Humidity Sensor | 
| `waterLeak` | Leak Sensor | 
| `airQualityPM25`<br/>`airQualityPM25Avg`<br/>`airQualityPM10`<br/>`airQualityPM10Avg` | Air Quality Sensor | 
| `carbonDioxide`<br/>`carbonDioxideAvg` | Carbon Dioxide Sensor |
| `lightningEvents`<br/>`lightningDistance`<br/>`lightningTime` | Motion Sensor |
| `airGap`<br/>`currentDepth`<br/>`totalDepth` | Motion Sensor |
| `battery` | Battery |

> :warning: **The plugin does not currently implement barometric (pressure) services and PM1.0/PM4.0 air quality services.**

## Default Triggers
When a Motion Sensor service is created, its triggering is defined by the Trigger Mode set in the plugin Advanced settings.  The Trigger Mode will apply to all default / base Motion Sensor services, but not to any Motion Sensor services created through [custom triggers](#custom-triggers). These can be used in HomeKit for running automations that depend on changes to the data properties.

| Trigger Mode | Triggers When |
| -------- | ------- |
| All changes | the data property value changes (any change) | 
| Changes to zero | the data property value changes to zero | 
| Changes from zero | the data property value changes to non-zero |
| Changes to/from zero | the data property value changes to zero OR changes to non-zero |


## Custom Triggers

Custom triggers can be configured in the `Threshold Triggers` section of the plugin UI. A custom trigger will create a new Motion Sensor service on the accessory that triggers only on the condition set by the user (more than or less than a specific value). Note that the default / base Motion Sensor with default triggering will still be created even if a custom trigger is created for the same data property.   

In the example below, a trigger is set up for 'Wind Gust > 12mph' and 'Wind Gust > 22mph' which allows for running automations for light/moderate winds (eg. turn off outdoor fountain) and for high winds (eg. close balcony awning).

<span align="center" style="text-align:center">
<div align="center" style="text-align:center">

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example2-plugin-ui.png" alt="Plugin UI with configured threshold triggers" height="400"/>&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example2-app.png" alt="Threshold triggers shown in Controller App" height="400"/>

*Threshold Triggers in Plugin UI and corresponding Threshold Sensors in Controller App*

<br>

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example2-hb.png" alt="Homebridge UI with threshold services" height="200"/>

*Services for Threshold Triggers in Homebridge UI*

</div>
</span>

Another example for threshold triggers is monitoring tank levels. 'Tank level low' and 'Tank level high' could both be used to automate an alert to check the water level in a tank.

<span align="center" style="text-align:center">
<div align="center" style="text-align:center">

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example1-plugin-ui.png" alt="Plugin UI with configured threshold triggers" height="400"/>&nbsp;&nbsp;<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example1-app.png" alt="Threshold triggers shown in Controller App" height="400"/>

*Threshold Triggers in Plugin UI and corresponding Threshold Sensors in Controller App*

<br>

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/thresholds/example1-hb.png" alt="Homebridge UI with threshold services" height="200"/>

*Services for Threshold Triggers in Homebridge UI*

</div>
</span>

> :information\_source: If you need additional help with setting threshold triggers, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).
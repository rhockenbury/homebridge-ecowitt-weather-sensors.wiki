> :information\_source: If you need additional help with setting name overrides, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).

Each name override requires setting a service identifier to specify **which data** on **which device** should have a custom name. The tricky part is getting the format of the service identifier set correctly. 

The service identifier is specified in the form `YYYY(CHZ):<data-property>`.

`YYYY` is the device id (e.g. WH41) <br/>
`(CHZ)` is the optional channel id if the device uses a channel (e.g. CH1)  <br/>
`<data-property>` is the name of the service that represents specific data (e.g. indoorTempeature)  <br/>

Step 1. The device id (`YYYY`) and channel id (`CHZ`) can be found from the Home app (or third party apps) by looking for the "Serial Number" property of the service.  

<span align="center" style="text-align:center">
<div align="center" style="text-align:center">

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/master/docs/assets/set-nameoverride-1.png" alt="Serial Number in Home App" width="200"/>   <img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/master/docs/assets/set-nameoverride-2.png" alt="Serial Number in Controller App" width="200"/>

*Finding the serial number for a service*

</div>
</span>

Step 2. The data property will always be one of the following strings:
<br/><br/>`windDirection`<br>`windSpeed`<br/>`windGustSpeed`<br/>`windMaxDailySpeed`<br/>`rainRate`<br/>`rainEventTotal`<br/>`rainHourlyTotal`<br/>`rainDailyTotal`<br/>`rainWeeklyTotal`<br/>`rainMonthlyTotal`<br/>`rainYearlyTotal`<br/>`solarRadiation`<br/>`uvIndex`<br/>`temperature`<br/>`humidity`<br/>`indoorTemperature`<br/>`indoorhumidity`<br/>`soilMoisture`<br/>`leafWetness`<br/>`waterLeak`<br/>`airQualityPM25`<br/>`airQualityPM25Avg`<br/>`airQualityPM10`<br/>`airQualityPM10Avg`<br/>`carbonDioxide`<br/>`carbonDioxideAvg`<br/>`lightningEvents`<br/>`lightningDistance`<br/>`lightningTime`<br/>`airGap`<br/>`currentDepth`<br/>`totalDepth`<br/>`battery`<br/><br/>

To get the right data property, navigate to the [Supported Devices](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors#supported-devices) section of the README and look at the `Service` column once you find your device (from Step 1) in the table.  The `Service` column will show the services (data properties) available for a particular device, and then this can be cross-referenced with the data property list above. 

For example, from the [Supported Devices](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors#supported-devices) table, the WH65 supports `Wind Direction` as shown in the `Service` column which would correlate to `windDirection` from the list above - which gives the full service identifier as `WH65:windDirection` to override the name of the wind direction property on the WH65 sensor array. 

Some more examples of setting name overrides.
| Service Id  |  Name Override |
| -------- | ------- |
| WH51CH1:soilMoisture | Monstera Pot |
| WH51CH2:soilMoisture | Vege Patch |
| BASE:indoorTemperature | Downstairs Temp | 
| WH25:battery | Utility Room Temp Batt | 
| WH26:humidity | Outside Humidity | 

The table above would translate to the following inside the Plugin UI:

<span align="center" style="text-align:center">
<div align="center" style="text-align:center">

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/master/docs/assets/set-nameoverride-3.png" alt="Name Overrides in Plugin UI" width="400"/>

*Setting Name Overrides in Plugin UI*

</div>
</span>

> :information\_source: If you need additional help with setting name overrides, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).

Each name override requires setting a service identifier to specify **which data** on **which device** should have a custom name. The tricky part is getting the format of the service identifier set correctly. 

The service identifier is specified in the form `YYYY(CHZ):<data-property>`.

`YYYY` is the device id (e.g. WH41) <br/>
`(CHZ)` is the optional channel id if the device uses a channel (e.g. CH1)  <br/>
`<data-property>` is the name of the service that represents specific data (e.g. indoorTempeature)  <br/>

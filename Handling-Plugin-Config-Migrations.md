WIP - Not ready for consumption

> :information\_source: If you need additional help with config updates, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).

The plugin will occasionally require changes to the plugin config to support new features.  Whenever a plugin config change is required, the plugin will indicate so in the startup logs in Homebridge.  An updated version of the plugin config (in json format) will be printed to the Homebridge logs for the user to copy and paste into the plugin config JSON editor.  The plugin will prompt the user with this message on every plugin startup until the config is updated.

> :warning: The plugin code will work fine with older versions of the plugin config (internally it auto-updates it before using the config), but the plugin UI may have unexpected behavior since the plugin UI expects the latest config version.

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/config-updates/config-update-prompt.png" alt="Homebridge Logs Prompting for Config Update" width="1000"/>

*Homebridge Logs prompting for Config Update*

### Step 1: Copy the Updated Config

The updated config is printed to the Homebridge logs. Copy the updated config straight from the Homebridge logs (highlight -> right click -> copy). 

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/config-updates/copy-plugin-config.gif" alt="Copying plugin config from Homebridge logs" width="1000"/>

*Copying plugin config from Homebridge logs*

### Step 2: Paste the Updated Config

The JSON config editor is on the 'Plugins' tab on Homebridge.  Select the 'homebridge-ecowitt-weather-sensors' plugin and 'JSON Config' to open the editor.  Paste the updated config, save, and restart.  The restart is necessary so the plugin can load the updated config.

<img src="https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/dev_lds/docs/wiki/config-updates/paste-plugin-config.gif" alt="Copying plugin config from Homebridge logs" width="1000"/>

*Paste plugin config to JSON config editor*

> :information\_source: If you need additional help with config updates, please file a [help request](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new?template=support-request.md).
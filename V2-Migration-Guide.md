Version v2.x of this plugin requires a different plugin config structure than prior v1.x versions.  The plugin config structure was changed to enable more flexibility and support additional features. To support this change in structure, the plugin config version must be migrated to a v2-compatible structure. 

<strong>If you are moving from any v1 Ecowitt plugin version to the v2+ version of this plugin, and you want to preserve your plugin config, a migration needs to be done. </strong> This includes those that are running another fork of the Homebridge Ecowitt plugin (supported by other authors) that are migrating to this Homebridge Ecowitt plugin.  For example, you might be running - 

- `v1.0`, `v1.1` from [spatialdude](https://github.com/spatialdude)
- `v1.2`, `v1.3` from [ochong](https://github.com/ochong)
- `v1.4` from [pavelserbajlo](https://github.com/pavelserbajlo)

If you are currently using any of these mentioned versions, you should follow [Case 1](#migrate-from-v1-of-another-ecowitt-plugin-to-v2-of-this-plugin) to migrate to v2.  If you are already running v1 of this plugin, you should follow [Case 2](#migrate-from-v1-of-this-plugin-to-v2-of-this-plugin) to migrate to v2.

Case 1: [Migrate from v1 of *another* Ecowitt Plugin to v2 of this Plugin](#migrate-from-v1-of-another-ecowitt-plugin-to-v2-of-this-plugin)

Case 2: [Migrate from v1 of *this* Ecowitt Plugin to v2 of this Plugin](#migrate-from-v1-of-this-ecowitt-plugin-to-v2-of-this-plugin)

> :warning: **Migration is only really necessary to preserve your plugin config.  If you have a simple plugin config, or want to "start fresh" you can jump directly to v2 of this plugin and configure the plugin from scratch.  The [Getting Started Guide](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors?tab=readme-ov-file#getting-started) will help walk you through the set up.**

> :warning: **Unfortunately, existing Ecowitt accessories cannot be preserved when moving to v2. After migrating to v2, the first received data report will trigger the creation of new Ecowitt accessories.  It's recommended to revisit any automations and scenes in Homekit associated with your Ecowitt devices to ensure they are configured properly after the migration to v2.**


## Migrate from v1 of *another* Ecowitt Plugin to v2 of this Plugin

[![V2 Config Migration - Case 1](https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/master/docs/assets/v2-migrate-video-1.jpeg)](https://www.youtube.com/watch?v=toLbGXTidXI)

### Step 1 - Install the new Ecowitt Plugin

On the Homebridge UI "Plugins" tab, search for "Ecowitt" and find `homebridge-ecowitt-weather-sensors`.  Select to install the plugin. A Homebridge restart will be required. 

### Step 2 - Disable the old Ecowitt Plugin

On the "Plugins" tab, find the old Ecowitt plugin. The old plugin is likely named `@spatialdude/homebridge-ecowitt`, `@ochong/homebridge-ecowitt` or `@pserb/homebridge-ecowitt`.  Select to "Disable" the plugin.  A Homebridge restart will be required. 

### Step 3 - Copy the v2 Config 

On startup, the plugin will detect whether it's configured with a v1 or v2 config.  If it detects a v1 config, the plugin will generate a migrated v2 config, and output this new v2 config to the Homebridge logs.  Find the new v2 config in the Homebrige logs and copy it. 

### Step 4 - Update Plugin Config 

Head back to the "Plugins" tab, and select "JSON config" on the new plugin `homebridge-ecowitt-weather-sensors`. Delete the existing JSON config, and paste in the JSON config that was copied from the Homebridge logs.  Make sure to include the full JSON object which includes the starting `{` and ending `}`.  A Homebridge restart will be required. 

#### Step 5 - Uninstall the old Ecowitt Plugin 

On the "Plugins" tab, find the old Ecowitt plugin and select to "Uninstall." :warning: Unselect the checkbox that say "Remove Plugin Config?" :warning: and select "Uninstall." A Homebridge restart will be required. 

### Step 6 - Verify Plugin 

You should now be running v2 of the new plugin with a v2 config. Check the Homebridge logs to see if the plugin is logging any warnings or errors. Now is also a good time to revisit any automations and scenes in Homekit associated with your Ecowitt devices to ensure they are configured properly after the migration to v2. Please [report any issues](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new) associated with the upgrade. 

## Migrate from v1 of *this* Ecowitt Plugin to v2 of this Plugin

[![V2 Config Migration - Case 2](https://raw.githubusercontent.com/rhockenbury/homebridge-ecowitt-weather-sensors/master/docs/assets/v2-migrate-video-2.jpeg)](https://www.youtube.com/watch?v=FyPH62xLO_s)

### Step 1 - Upgrade to Latest v2 Version 

Select "Manage Version" on the Homebridge UI "Plugins" tab.  Select the latest v2 version and hit "Install."  A Homebrige restart will be required.

### Step 2 - Copy the v2 Config 

On startup, the plugin will detect whether it's configured with a v1 or v2 config.  If it detects a v1 config, the plugin will generate a migrated v2 config, and output this new v2 config to the Homebridge logs.  Find the new v2 config in the Homebrige logs and copy it. 

### Step 3 - Update Plugin Config 

Head back to the "Plugins" tab, and select "JSON config" on the plugin. Delete the existing JSON config, and paste in the JSON config that was copied from the Homebridge logs.  Make sure to include the full JSON object which includes the starting `{` and ending `}`.  A Homebridge restart will be required. 

### Step 4 - Verify Plugin 

You should now be running v2 of the plugin with a v2 config. Check the Homebridge logs to see if the plugin is logging any warnings or errors. Now is also a good time to revisit any automations and scenes in Homekit associated with your Ecowitt devices to ensure they are configured properly after the migration to v2. Please [report any issues](https://github.com/rhockenbury/homebridge-ecowitt-weather-sensors/issues/new) associated with the upgrade. 




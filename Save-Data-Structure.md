Sava Data verion 7:
```
{
version: 7,
controls: {
	extra_controls: false,
	less_controls: false,
	layout: 0,
	controls_separate: true,
	controls_size: 1,
	consoles_visible: 0,
	hyperlink_pause: true
},
dev: {
	devlogs: false,
	iframe: false
},
radiolist: {
	disabled_radios: [],
	disabled_radios_2k: [],
	secrets_found: [],
	secrets_found_2k: [],
	image_rendering: 0,
	speed: 0,
	display_names: false
},
startup: {
	startup_pause: false,
	startup_volume: 100,
	startup_radio: "PLGgeOJev8QMT_4I6NP_BmgSUpQkiTddNf",
	startup_radio_2k: "fungiradio",
	startup_event: true,
	saveprogress_enabled: false,
	saveprogress_index: 0
},
extra: {
	bumpers_enabled: true,
}
```

# Definitions:
### controls
* `controls.extra_controls` [bool]: Whether the extra controls are enabled
* `controls.less_controls` [bool]: If true, removes all controls but volume.
* `controls.layout` [num]: Currently unused, will determine which layout you use. 0: desktop/default, 1:mobile, 2: controls only
* `controls.controls_separate` [bool]: Currently unused, will determine whether the controls are on a separate line as the ticker.
* `controls.controls_size` [num]: Currently unused, will change how large the controls are,
* `controls.consoles_visible` [num]: Currently unused, will change the visibility of control. 0: completely visible, 1: hide all but ticker, 2: hide all.
* `controls.hyperlink_pause` [bool]: Whether the player should pause or not when opening a link.

### dev
* `dev.devlogs` [bool]: Whether to print console logs in the console or not.
* `dev.iframe` [bool]: Show or hide the iframe.

### radiolist
* `radiolist.disabled_radios` [arr]: List of all disabled radios.
* `radiolist.disabled_radios_2k` [arr]: List of all disabled radios on FR2k.
* `radiolist.secrets_found` [arr]: List of all discovered secrets.
* `radiolist.secrets_found_2k` [arr]: List of all discovered secrets on FR2k.
* `radiolist.image_rendering` [num]: Changes image scaling methods. 0: default, 1: smooth, 2: pixelated, 3: crisp edges.
* `radiolist.speed` [num]: Changes the speed the radiolist appears. 0: normal, 1: fast, 2: faster, 3: instant, 4: slowest, 5:slower, 6: slow
* `radiolist.display_names` [bool]: Whether to show the radio names under each radio.

### startup
* `startup.startup_pause` [bool]: Whether to pause when first loading a radio.
* `startup.startup_volume` [num]: What volume to startup on,
* `startup.startup_radio ` [string]: The radio you startup on,
* `startup.startup_radio_2k` [string]: The radio you startup on FR2k,
* `startup.startup_event` [bool]: Whether to always start on event radio.
* `startup.saveprogress_enabled` [bool]: Whether FR2k save progress is enabled.
* `startup.saveprogress_index` [num]: What index of your FR2k save progress to load at startup.

### extra
* `bumpers_enabled` [bool]: Currently unused, whether bumpers can appear.

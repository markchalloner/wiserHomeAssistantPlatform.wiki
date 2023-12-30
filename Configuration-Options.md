Select the configure link from the integrations page. This will then show the config screen - now configure it appropriately.

![image](https://github.com/markchalloner/wiserHomeAssistantPlatform/assets/665830/ee5245ba-b6a1-4320-8569-c87b986ab003)

## Main Parameters

...

## Hot Water Climate Parameters

![image](https://github.com/markchalloner/wiserHomeAssistantPlatform/assets/665830/d3d3093a-5850-4777-92bf-e9de513a911e)

`Enable The Climate Entity` here you enable this entity which is disabled by default for users who may not have a hot water compatible hub or are upgrading.

`Hot Water Auto Mode` modifies the way the Auto (Scheduled) mode works. There are 2 options:

* Normal - the functionality is the same as a traditional hot water cylinder thermostat and the Wiser app room heating. During an `On` schedule the hot water will heat to the target temperature whenever it drops below that target
* Once - the hot water will heat to the target temperature once during an `On` schedule and remain in Idle for the remainder even if the temperature drops below the target

`Hot Water Heat Mode` modifies the way the Heat (Manual) mode works. There are 2 options:

* Normal - the functionality is the same as the Wiser app, the hot water can either be on (HEAT) or off (OFF). This has the effect that once the temperature reaches the target the hot water is turned off fully and is not turned on again automatically
* Override - uses overrides to track Heat mode in Idle vs Off mode. This allows the hot water heating to be turned on and off but is somewhat incompatible with the Wiser app

`Default Hot Water Target Temperature (°C)` is the temperature at which to turn off the hot water heating on a HA restart.

## Automation Parameters

...
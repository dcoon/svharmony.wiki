## Lighting
### Navigation Lighting
Navigation lights are hardwired to breakers in the DC distribution panel.  All nav lights are marine grade LED fixtures. 

| Breaker Label     | Lights                    |
| ----------------- | ------------------------- |
| Navigation Lights | Both bow and stern lights |
| Tri Color         | Masthead tri color        |
| Anchor Light      | Masthead anchor light     |
| Steaming Light    | Mid mast steaming light   |
| Deck Light        | Mid mast deck light       |

Other than the deck light, all navigation lights are Hella 3nm sealed LED lights. The LED bulbs cannot be changed or serviced. The  Hella deck light uses standard H3 type car headlight bulbs and have been retrofitted with high intensity LED fog light bulbs.
### Cabin Lighting
Cabin lights are powered in three zones from distribution panel breakers labeled Port Lights, Salon Lights, and Starboard Lights. Power for each zone is fed to an ATC fuse block then either a locally switched light fixture or an LED controller. There are 5x Shelly RGBW2 LED controllers with 4 circuits each totally 16 light circuits.  They are connected via Wifi to  Home Assistant. Cabin lights are switched by Zigbee wall switches located near each light.  A Zigbee controller connected to Home Assistant coordinates on/off/dim commands between switches and led controllers.  Lights can also be  controlled via the Home Assistant mobile app, a web browser, mobile app, or Victron MQTT.

#### Example Lighting Circuit
```mermaid
	flowchart-elk
	
	switch ===|zigbee| ha[Home Assistant] ---|wifi| controller --- light((led))
	
	network[/Network breaker/] ---|dc| ha
	lights[/Lights breaker/] ---|dc| fuseblock[/fuse block/] ---|5A| controller
	
	browser -. wifi .- ha
	browser ---|wifi| controller
```
#### Light Controller
| Controller | Location | Controls |
| ---- | ---- | ---- |
| Port Cabin | Settee by HVAC | Port cabin lights |
| Starboard Cabin | Settee by Victron equipment | Starboard cabin lights |
| Aft Cabin | Aft cabin locker | Aft cabin, starboard head, and transom |
| Salon | Salon locker behind radio | Salon and cockpit |
| Port Head | Port engine room | Port pantry, head, shower, and transom |
There are 5x Shelly RGB2 LED controllers connected via wifi to the router and Home Assistant. For troubleshooting, each controller can be accessed via a browser at addresses 192.168.3.11-15.  Via the web page you can turn on/off/dim individual light circuits and update firmware. If the controller web page is inaccessible, try restarting the controller. If it still isn't accessible, and isn't connected to the router, look for a Wifi SSID named "Shelly-####". If it exists, the controller had trouble connecting to the router and reset itself. Reconnect the controller to the router and verify Home Assistant recognizes it again.
#### Light Switch
Wall switches are Ikea Tradfri Zigbee on/off/dim switches. They are each powered by a 2032 coin cell battery. Battery charge can be checked via Home Assistant. For troubleshooting, check the switch status and log in Home Assistant under Settings -> Devices -> switch name. Pressing the switch should immediately log an event in the log. If no event is logged, try repairing the switch. Each button press should trigger an automation which pairs the switch with the lights it should control. Check the automation is working via the automation log under Settings -> Automation.  Each button press should trigger an automation.
#### Light Automation
Home Assistant coordinates switch on/off/dim presses and lights turning on/off/dimming. 

- Integration - plugins that recognize and control external devices. Lighting uses 2 integrations:
	- Shelly - to discover and control Shelly devices connected to the boat wifi
	- Zigbee - to discover and receive button presses from Tradfri dimmer switches
- Device - each physical device discovered by the integrations is configured in HA as a device
- Channel - Shelly devices have 4 channels. Tradfri switches only have 1.
- Automation - Scripts that respond to a trigger like a button press and control another device like toggling a light. Each switch has an automation that connects it to its led channel.
- Blueprint - A helper that makes configuring automation scripts easier. To attach a new switch to a new channel, create a new Autmation and select "Tradfri Dimmer Switch" blueprint. It will prompt you to select the switch and shelly channel and setup the automation script automatically.

```mermaid
flowchart-elk

integrations ---|zigbee| switch
integrations ---|shelly| shelly --- channel
switch ---|triggers| blueprint ---|on/off/dim| channel

```
#### Cabin Lighting Schematic
```mermaid
flowchart-elk LR

PortLightsBreaker ---|10A| PortFuseBlock
PortFuseBlock ---|5A| PortLedController
PortLedController --- PortCabinLights
PortLedController --- PortReadingLightForward
PortLedController --- PortReadingLightAft
PortLedController --- PortPantryLights

PortFuseBlock ---|5A| PortAftFuseBlock
PortAftFuseBlock ---|5A| PortAftLedController
PortAftLedController --- PortHeadLight
PortAftLedController --- PortShowerLight
PortAftLedController --- PortCourtesyLights
PortAftLedController --- PortTransomCourtesyLights
PortAftFuseBlock ---|5A| PortEngineRoomLight

PortFuseBlock ---|5A| PortLoungeLights
PortLoungeLights --- PortLaundryLight
PortLoungeLights --- PortLoungeLight
PortLoungeLights --- PortDownLight


SalonLightsBreaker ---|10A| SalonLightsFuseBlock
SalonLightsFuseBlock ---|5A| SalonLightsLedController
SalonLightsLedController --- SalonLightsPort
SalonLightsLedController --- SalonLightsMiddle
SalonLightsLedController --- SalonLightsStarboard
SalonLightsLedController --- SalonLightsCockpit
SalonLightsFuseBlock ---|5A| NavDeskChartLight

StarboardLightsBreaker ---|10A| StarboardLightsFuseBlock
StarboardLightsFuseBlock ---|5| StarboardLightsLedController
StarboardLightsLedController --- StarboardCabinLights
StarboardLightsLedController --- StarboardReadingLightsForeward
StarboardLightsLedController --- StarboardReadingLightsAft

StarboardLightsFuseBlock ---|5| StarboardLoungeLights
StarboardLoungeLights --- StarboardWatermakerLight
StarboardLoungeLights --- StarboardLoungeLight
StarboardLoungeLights --- StarboardDownLight

SalonLightsFuseBlock ---|5A| StarboardAftLightsLedController
StarboardAftLightsLedController --- StarboardHeadLight
StarboardAftLightsLedController --- StarboardAftCabinLight
StarboardAftLightsLedController --- StarboardReadingLights
StarboardAftLightsLedController --- StarboardTransomCourtesyLights

```

#### Cabin Light Locations
![Harmony Cabin Lights](cabinlights.png) 


#### Troubleshooting

1. Make sure Network and Port|Salon|Starboard Lights breakers are on and the router is working
2. Turn light on/off via [Home Assistant](ha.home.arpa) web page or app
	1. If it works, check the Zigbee switch automation
	2. If it doesn't work, check power to the controller and that the controller is reachable via web page
3. Turn light on/off via the LED controller web page 192.168.3.11-15.
#### Reset
1. Press and hold the factory reset button for 10 seconds. Status led will blink.
2. Follow the steps in "Replacing a controller"

#### Replacing a Shelly Controller
1. Power on the new Shelly device
2. With either the Shelly mobile app or a browser, connect to the Shelly's wifi access point. The default wifi ssid will be something like *shellyrgbw2-35FA58*. Once connected, the url is http://192.168.33.1. Reference the steps in the Shelly manual [^1].
4. Make the following changes:
	1. Change Work Mode to White (default is RGBW).
	2. Connect the Shelly to the boat's wifi by changing wifi mode to Client and choosing the correct ssid, previously svHarmony24, and password. Note: Shelly only supports 2.4MHz wifi. This will disconnect the mobile app or browser as the Shelly tries to connect to the boat wifi. If it cannot connect after a few attempts, it will restore its default access point and wait for you to connect and try again.
	3. Optional but recommended. Upgrade the firmware.
		1. Connect to the boat wifi
		2. Using the Shelly mobile app or browser, reconnect to the Shelly
		3. Update the firmware. This will only work if the boat is connected to the internet.
5. In Home Assistant
	1. The new Shelly should be discovered automatically and waiting to be configured in the Notifications menu in the sidebar. If it isn't, go to integrations-Shelly and click reload.
	2. Optional: check that the new Shelly device is working properly in Home Assistant by clicking on the Device and toggling each channel. The lights should go on/off.
	3. Replace the old shelly:
		1. Temporarily rename the old Shelly device. Ie. from "Salon Lights" to "Salon Lights - OLD".
		2. Rename the Shelly device to match the old controller name. Ie. "Salon Lights". 
		3. Rename each channel 1-4 to match the old controller channels. Ie. "Cockpit Lights"
		4. Verify the "Tradfri Dimmer Switch" automations work with the new device by triggering each automation channel in Home Assistant. If a channel doesn't work, verify the new device and channel names match the old ones. Or update the automation to match the new names.

	

[^1]:https://kb.shelly.cloud/__attachments/63864967/App%20Guide?inst-v=dd456c15-eb79-423d-82f6-ed9064a7cc66
### Recessed Light Bulbs
Overhead recessed lights are Hella 75mm Euro lights retrofitted with LED bulbs. The bulbs use standard G4 pin bases. Many retrofit bulbs are too long. The length of the bulb needs to be < 24mm from top of the pins to the tip or 32mm LOA.


![[Pasted image 20240117174115.png]]
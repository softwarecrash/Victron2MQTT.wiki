The Victron devices can be remote controlled over the victron RX Port.

the remote function can be set in the Victron App
![grafik](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/424f7c2e-8857-4b91-92c3-ad2b2a858315)
![grafik](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/1f7e3310-f059-4120-9ac1-13540b903dd6)


Over WebUI just switch the state with the switch

over webhook:

`http://<DEVICE_IP>/set?remotecontrol=1`  Switch the remote channel On

`http://<DEVICE_IP>/set?remotecontrol=0`  Switch the remote channel Off

over MQTT:

`<topic>/Remote_Control` set to `true` or `false`


get the remote Control state with

`<topic>/Remote_Control_State`
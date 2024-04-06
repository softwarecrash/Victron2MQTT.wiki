The Victron devices can be remote controlled over the victron RX Port, the remote function can be set in the Victron App.

Over WebUI just switch the state with the switch

over webhook:

`http://<DEVICE_IP>/set?remotecontrol=1`  Switch the remote channel On

`http://<DEVICE_IP>/set?remotecontrol=0`  Switch the remote channel Off

over MQTT:

`<topic>/Remote_Control` set to `true` or `false`


get the remote Control state with

`<topic>/Remote_Control_State`
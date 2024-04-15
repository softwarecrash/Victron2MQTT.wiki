The Victron devices can be remote controlled over the victron RX Port.

the remote function can be set in the Victron App
![grafik](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/94067c07-cb20-4f83-97b1-64defd38f3c0)
![grafik](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/c1abf6d2-41f5-42e0-9e1b-817b5971d9a7)


Over WebUI just switch the state with the switch

over webhook:

`http://<DEVICE_IP>/set?remotecontrol=1`  Switch the remote channel On

`http://<DEVICE_IP>/set?remotecontrol=0`  Switch the remote channel Off

over MQTT:

`<topic>/Remote_Control` set to `true` or `false`


get the remote Control state with

`<topic>/Remote_Control_State`
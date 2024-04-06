Over WebUI just switch the state with the switch

`http://<DEVICE_IP>/set?remotecontrol=1`  Switch the remote channel On

`http://<DEVICE_IP>/set?remotecontrol=0`  Switch the remote channel Off

`<topic>/Remote_Control` | `true` or `false`

get the remote Control state with
`<topic>/Remote_Control_State`
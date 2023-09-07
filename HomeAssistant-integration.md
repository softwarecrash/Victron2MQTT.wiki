The integration of Victron2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

* # Requirements:


**1. MQTT broker installed in HomeAssistant**


<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>

**2. Victon2MQTT must be installed and configured.**

![266216353-1f66c7d1-dbbb-4d02-9ed4-1f4c0320ef77](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/bfee38eb-e6fa-4f82-8792-a364eb297d77)


**3. There must be data in the WebUI.**

![266217883-043721fe-8582-4b6f-b0bd-2c1b6269d62c](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/57140d4f-7335-43f7-aa01-9807ff0eaf7e)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![266217883-043721fe-8582-4b6f-b0bd-2c1b6269d62c](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/20957afe-83a2-4ba7-beb2-849877900d6e)



**2. Go to the address bar of the browser in WebUI and enter http://WebUI-IP/set?ha**

![266219878-238b1aef-4cef-4647-826c-79eb339895a5](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/a7926938-02c1-4182-90da-5bd23994d82d)
![266224949-8726577e-548b-4b60-a992-06eece8a26c2](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/d43956ec-81e2-46fe-8b46-9db250def9f7)



# Display in HomeAssistant


**1. As a device in MQTT list**

![Screenshot 2023-09-07 082904](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d)
![Screenshot 2023-09-07 082904](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d)


**2. The device itself**

![266224285-d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/02de9cc9-b883-41c7-baca-ba9accf5783b)
![Screenshot 2023-09-07 083039](https://github.com/Jarnsen/Victron2MQTT-HomeAssistant/assets/15807572/fb6d1b2d-b08f-4e08-a3c6-0fb530753c70)

**3. In the dashboard**

![266224632-fb6d1b2d-b08f-4e08-a3c6-0fb530753c70](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/5b85841f-ee01-4764-8bd3-54569cab0841)



thanks to [@Jarnsen](https://github.com/Jarnsen) for the work!
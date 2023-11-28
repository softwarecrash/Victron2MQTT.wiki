The integration of Victron2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>


**2. Victon2MQTT must be installed and MQTT configured.**

![286330780-a20f7c4e-f3c0-4eeb-bad2-d8fbbb7dca31](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/2e880963-f5cf-4404-9ebb-4a767bcace19)

**3. There must be data in the WebUI.**

![286331365-b34180dc-605f-4dc1-b107-424a5b1bc7e4](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/e6a0ae5d-65f3-4621-a68d-92de7f154565)




# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![286331365-b34180dc-605f-4dc1-b107-424a5b1bc7e4-1](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/84d12af7-fd7f-41d6-806a-7ff7709a9b68)



**2. Go to Settings**

![286331973-1a44df59-47a2-4405-95d1-6e60d65fc1ff](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/e22d7694-717b-458d-9d46-85eecd5e9050)


**3. Go to Configure and click HA Discovery on**

![286332208-a36ac157-e226-4cdd-b34c-b91bf7b742ea](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/b4042524-00b7-4a24-ac90-1cf409ffa32e)


**4. Click Save settings, the ESP will do a reboot**
![286332836-892fb7ec-e652-49da-a933-d5eb38a1fe5a](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/a4a3cdb7-727d-4328-9089-5fb177d88952)

![286332984-b90a2862-f519-4f4d-b275-defad03a21f7](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/b2b72fe9-3be3-46e9-9a59-9d8c3aec5228)




# Display in HomeAssistant


**1. As a device in MQTT list**

![266224285-d5ca3e19-9c20-4f4a-9e06-e3e446a3db5d](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/5f92c49e-7a11-476a-a6ff-3d8c6c042fc7)



**2. The device itself**

![286333354-6ca7203b-5e23-49bd-87ab-6d318f8185eb](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/e66ce19c-0206-4430-b3a0-84891cc8309a)
![286333492-b2b53730-de63-42a5-9978-ee6d405f9c99](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/1511a79c-034b-4ba3-9f45-72503748359e)



**3. In the dashboard**

![286333736-1390ebcb-c7fc-4e1a-b3e2-eed5ead22c6e](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/ae7cc5c8-af25-43c2-b9cf-86b5d5bbdcc5)
![286333928-0cb1f041-ab9a-4a68-8e51-2d92d38edcbe](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/5257eb92-7f65-4d79-afd9-c418152242c4)

# If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!
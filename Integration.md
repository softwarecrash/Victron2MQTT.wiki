# IOBroker



# HomeAssistant

* # Examples for IOT integrations

In the examples the mqtt topic is starting with VictronTestlauf/, please adapt if you have configured a different name and start topic in your device.

![FB7BA762-8E4A-44AE-871A-71B555B544DC](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/7883b622-4591-4747-a7bc-296ed3804519)
![5E542BEE-3A39-4E88-B727-84F478D05E92](https://github.com/softwarecrash/Victron2MQTT/assets/44615614/4582506f-663b-4349-99e5-e23507ae387b)
[Files](https://github.com/softwarecrash/Victron2MQTT/files/12427479/configuration.zip)
This contains the example configurations for HomeAssistant. A prerequesite is a completely configured mqtt support.

You can either add the content of mqtt-victron.yaml directly into the configuration.yaml file or add something similar like

mqtt: !include mqtt-victron.yaml

shown in the example configuration.yaml file.

thanks to [@Jarnsen](https://github.com/Jarnsen) for the work!
# genmon-ha-yaml

This repository contains a yaml file you can use to bring [genmon][genmon] into Home
Assistant via the [genmqtt][genmqtt] addon.

## Setup

1.  Set up [genmon][genmon]. There is a lot of documentation for this so it wont' be
    included here.

1.  Enable the [genmqtt][genmqtt] addon for genmon. Configure it to talk to your Home
    Assistant MQTT server.

    - Enable **JSON for Numerics**
    - Enable **Retain Data**

    Your config should look something like this:

    ![genmon mqtt config](images/genmon-mqtt-config.png "Genmon MQTT Config")

1.  Copy `genmon_mqtt.yaml` to the same directory as your `configuration.yaml` in
    Home Assistant.

1.  Add the following to your `configuration.yaml`:

    ```yaml
    homeassistant:
      packages:
        genmon_mqtt: !include genmon_mqtt.yaml
    ```

All of the entities are added into an MQTT device. It should look something like this:

![genmon mqtt device](images/device.png "Genmon MQTT Device")

## TODO

- There is no support for multiple generators.
- There is no support for changing the device name.
- There is no support for adding a root topic prefix.

Ideally, this should be changed to an integration instead of a yaml file. It would allow
for changing the device name, adding support for multiple generators, etc.

Alternatively, it would be nice if home assistant's mqtt discovery was built in to
genmon itself.

[genmon]: https://github.com/jgyates/genmon
[genmqtt]: https://github.com/jgyates/genmon/wiki/1----Software-Overview#genmqttpy-optional

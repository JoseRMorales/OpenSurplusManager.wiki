# How to use

Open Surplus Manager will try to control your devices so that they use all the available power that your solar panels generate. To do so, it will try to turn on, turn off or regulate the configured devices trying to match the generated power with the consumed power.

## Configuration

To configure the devices and the data that OSM needs to work a `config.yaml` file needs to be populated.

An example of this file is provided in the [repository](https://github.com/JoseRMorales/OpenSurplusManager/blob/main/config.example.yaml).

### Integrations configuration

There are you types of integrations:

* Consumption integration: Dedicated to read values from devices and surplus power data.
* Control integration: Dedicated to control a device.

For each integration a user wants to use is needed to declare it in the config file in de _integrations_ section. The declaration consists of the name of the integration and the required and optionals values for that integration. You only need to declare the your system needs.
Example:

```
integrations:
  http_get:
    timeout: 15
  http_post:
  mqtt_sub:
    hostname: localhost
    port: 1883
    username: user1
    password: 1234

```

The current available integrations their configuration are the following ones:

Consumption integrations:
* http_get: For polling data via HTTP GET.
    * timeout: The waiting time between pollings.
* mqtt_sub: To subscribe to a MQTT topic.
    * hostname: The MQTT instance hostname.
    * port (Optional, default: 1883): The MQTT instance port
    * username (Optional): The MQTT instance username.
    * password (Optional): The MQTT instance password.

Control integrations:
* http_post: To post data to a device via HTTP.

### Core configuration

Some values used by the core algorithm can be changed to customise the software operation. Example:

```
surplus_margin: 100
grid_margin: 100
```

- surplus_margin (Optional, default: 100): Means the amount of power in watts should the system aim for. A positive value means that OSM will try to feed that amount of power to the grid and a negative value means that it will try to consume that amount of power from the grid. For example, the default value is 100 watts so the system will try to consume 100 watts less than the generated power so 100 watts can be fed into the grid.
- grid_margin (Optional, default: 100): Means the amount of grid power in watts is tolerated in case of a power peak. In some cases, a small amount of power is demanded for a short time, instead of overreacting to that power peak you can configure how many watts are tolerated. For example, with the default values, you normally have around 100 watts of surplus and in a value reading you are starting to get power from the grid, the system will not start to manage the power (turning off or regulating devices) until the power from the grid is higher than 100 watts.

### Surplus configuration

Surplus data will use a consumption integration. To configuration will look like this:

```
surplus:
    http_get:
      path: http://localhost:8000/surplus_production
```

The type of integration should be declared and then the specific requirements of the integration should be populated. This type of entries are called entities.

### Devices configuration

The system expects a list of devices after the keyword _devices_ that it should manage. Example:

```
  - name: "device1"
    type: switch
    expected_consumption: 1600
    consumption_integration: 
      name: http_get
      path: http://localhost:8001/device1/consumption
    control_integration:
      turn_on: 
        name: http_post
        path: http://localhost:8001/device1/switch
        method: POST
        headers:
          Content-Type: application/json
        body:
          state: "on"
      turn_off:
        name: http_post
        path: http://localhost:8001/device1/switch
        method: POST
        headers:
          Content-Type: application/json
        body:
          state: "off"

  - name: "device2"
  ...
```

Each device has a `name`, a `type` ("regulated" if consumption can be managed or "switch" if only switching control is allowed), a `expected_consumption` (which also means "minimum consumption" for regulated devices) and `max_consumption` (only for regulated devices).

Each device should have an entry named `consumption_integration` and the entries needed for the control under `control_integration` (`turn_off`, `tun_on` and ´regulate´ only for regulated devices).

Each entry has a entity with the configuration needed for each integration.

### Entities

As with integrations exists two types of entities, consumption entities and integration entities. The possible options for each integration entity are:

Consumption entities:
- http_get integration:
    - path: The entire URL that the http client will query the data.
- mqtt_sub integration:
    - topic: The topic that the MQTT client will subscribe.

Control entities:
- http_post:
    - path: The entire URL where the data is sent.
    - method: Http method to use (POST or PUT)
    - headers: Headers required by the query such Content-Type.
    - body: Data sent in the query body. For regulate entries the power can be inserted in the body with the $power keyword.

Devices should also has the key `name` with the integration name in each entity. See example config.yaml.
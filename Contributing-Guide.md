# Opening an issue

To report a bug o request a feature use the GitHub [issues](https://github.com/JoseRMorales/OpenSurplusManager/issues) and fill the template.

# Contributing

You can contribute to the code creating a [Pull Request](https://github.com/JoseRMorales/OpenSurplusManager/pulls).

# Adding a new integration

One of the main objectives of this project is to create an easy environment for the developers for creating their own integrations. As explained in https://github.com/JoseRMorales/OpenSurplusManager/wiki/How-to-use there are two types of integrations, consumption integrations and control integrations.

## Developing a control integration

Control integrations are the ones needed to manage your devices. To create a new integration place the module inside the "integrations" folder. The integrations has to inherit the following abstract class:

```python
@dataclass
class ControlIntegration(ABC):
    """Model for a control integration."""

    core: Core
    turn_on_entities: Dict[str, ControlEntity] = field(init=False, default_factory=dict)
    turn_off_entities: Dict[str, ControlEntity] = field(
        init=False, default_factory=dict
    )
    regulate_entities: Dict[str, ControlEntity] = field(
        init=False, default_factory=dict
    )

    @abstractmethod
    async def turn_on(self, device_name: str):
        """
        Abstract method to turn on a device.

        Parameters:
        device_name (str): The name of the device to turn on.
        """

    @abstractmethod
    async def turn_off(self, device_name: str):
        """
        Abstract method to turn off a device.

        Parameters:
        device_name (str): The name of the device to turn off.
        """

    @abstractmethod
    async def regulate(self, device_name: str, power: float):
        """
        Abstract method to regulate a device.

        Parameters:
        device_name (str): The name of the device to regulate.
        power (float): The power to regulate the device to.
        """
```

The new module also needs the following code:

- A `setup` method in charge of creating the class with the reference to the "core". It also needs to return the object created if the integration class needs to perform some clean-up process before closing. Example:

```python
async def setup(core: Core) -> HTTPPost:
    """
    Method called by main to initialize the HTTP POST integration.

    Parameters:
        core (Core): The core instance.

    Returns:
        HttpGet: The initialized HTTP POST integration to close the integration
        if needed.
    """
    return HTTPPost(core)

```

- As said before the integration class has to inherit from "ControlIntegration". Example:

```python
@dataclass
class HTTPPost(ControlIntegration):
    """HTTP Post integration class, inherits from ControlIntegration."""
```

- When the class object is created here you can create what you need to communicate with your devices, for example, a http client. Loading entities an other config also has to occur here. Example:


```python
    def __post_init__(self):
        logger.info("Initializing HTTP Post integration...")
        self.client = aiohttp.ClientSession()
        self.__load_entities()
```
- Loading entities from devices configuration should look like the following example:

```python
    def __load_entities(self):
        """Load entities from the core configuration."""
        for device in self.core.config.get("devices", []):
            entry_type = device["control_integration"]
            logger.debug("Loading device %s", device["name"])
            # Check if exists 'turn_on' in entry type
            if "turn_on" in entry_type and entry_type["turn_on"]["name"] == "http_post":
                self.turn_on_entities[device["name"]] = HTTPPostEntity(
                    name=device["name"],
                    path=entry_type["turn_on"]["path"],
                    method=entry_type["turn_on"]["method"],
                    headers=entry_type["turn_on"]["headers"],
                    body=entry_type["turn_on"]["body"],
                )

            # Check if exists 'turn_off' in entry type
            if (
                "turn_off" in entry_type
                and entry_type["turn_off"]["name"] == "http_post"
            ):
                self.turn_off_entities[device["name"]] = HTTPPostEntity(
                    name=device["name"],
                    path=entry_type["turn_off"]["path"],
                    method=entry_type["turn_off"]["method"],
                    headers=entry_type["turn_off"]["headers"],
                    body=entry_type["turn_off"]["body"],
                )

            # Check if exists 'regulate' in entry type
            if (
                "regulate" in entry_type
                and entry_type["regulate"]["name"] == "http_post"
            ):
                self.regulate_entities[device["name"]] = HTTPPostEntity(
                    name=device["name"],
                    path=entry_type["regulate"]["path"],
                    method=entry_type["regulate"]["method"],
                    headers=entry_type["regulate"]["headers"],
                    body=entry_type["regulate"]["body"],
                )
            device_name = device["name"]
            self.core.add_control_integration(device_name, self)
```

The entities has the individual information for each device action. These entities has to be created an inherits from "ControlEntity".

```python

@dataclass
class ControlEntity(ABC):
    """
    Model for a control entity. Control integrations entities
    should inherit from this class.
    """

    name: str
```

An example of integration control entity looks like this:

```python
@dataclass
class HTTPPostEntity(ControlEntity):
    """Model for a HTTP Post control entity, inherits from ControlEntity."""

    name: str
    path: str
    method: str
    body: dict
    headers: dict

```

- When all the entities are created the device must to be added to the "core" so it can call to the control methods (`turn_on`, `turn_off`, `regulate`)

- The control methods perform the communication with the device, example:

```python
    async def turn_on(self, device_name: str):
        """
        Turn on the device ordered by the core.

        Parameters
        device_name (str): The name of the device to turn on.
        """
        logger.info("Turning on device %s", device_name)
        entity = self.turn_on_entities.get(device_name)
        if entity:
            async with self.client.post(
                entity.path, headers=entity.headers, json=entity.body
            ) as response:
                logger.debug(
                    "Got response from device %s: %s", entity.name, response.status
                )
        else:
            logger.error("Device %s not found in control integration", device_name)
```

- If the integration has to perform clean-up tasks the `close` method has to be implemented, example:

```python
    async def close(self):
        """Safe close of the integration."""
        logger.info("Closing HTTP Post integration...")
        await self.client.close()
``` 

- Additionally if the integration also needs to perform periodical tasks and needs to be always running a `run` method can be implemented and called in `setup` using "asyncio" (not common for control integrations but in consumption integrations).


## Developing a consumption integration

Consumption integrations are the ones that read the power values from devices or surplus. To create a new integration place the module inside the "integrations" folder. The integrations has to inherit the following abstract class:

```python
@dataclass
class ConsumptionIntegration(ABC):
    """Model for a consumption integration."""

    core: Core
    entities: List[ConsumptionEntity] = field(init=False, default_factory=list)
```

The new module also needs the following code:

- A `setup` method in charge of creating the class with the reference to the "core". It also needs to return the object created if the integration class needs to perform some clean-up process before closing. Because the integration needs to be always running an "asyncio" task is created for that purpose. Example:

```python
async def setup(core: Core) -> HttpGet:
    """
    Method called by main to initialize the HTTP GET integration.

    Parameters:
        core (Core): The core instance.

    Returns:
        HttpGet: The initialized HTTP GET integration to close the integration
        if needed.
    """
    http_get = HttpGet(core)
    asyncio.create_task(http_get.run())

    return http_get
```

- The integration has to inherit from "ConsumptionIntegration". Example:

```python
@dataclass
class HttpGet(ConsumptionIntegration):
    """HTTP GET integration class, inherits from ConsumptionIntegration."""
```
- When the class object is created here you can create what you need to communicate with your devices, for example, a http client. Loading entities and other config also has to occur here. Example:

```python

    def __post_init__(self):
        logger.info("Initializing HTTP GET integration...")
        self.client = aiohttp.ClientSession()
        self.__load_entities()
        self.__timeout = self.core.config["integrations"]["http_get"].get(
            "timeout", self.__timeout
        )
```
- Loading entities from devices configuration should look like the following example:

```python
    def __load_entities(self):
        """Load entities from the core configuration."""
        if "surplus" in self.core.config and "http_get" in self.core.config["surplus"]:
            surplus = HTTPGetEntity(
                device=None,
                consumption_type=ConsumptionType.SURPLUS,
                name="Surplus",
                **self.core.config["surplus"]["http_get"],
            )
            self.entities.append(surplus)

        for device in self.core.config.get("devices", []):
            integration_name = device["consumption_integration"]["name"]
            if integration_name == "http_get":
                device_config = device["consumption_integration"]
                logger.debug("Loading device %s", device["name"])
                device_name = device["name"]
                device = self.core.get_device(device_name)
                consumption_entity = HTTPGetEntity(
                    consumption_type=ConsumptionType.DEVICE,
                    device=device,
                    **device_config,
                )
                self.entities.append(consumption_entity)
```

Here is important to get the Device object from the core and add it to the entity so you can easily modify the consumption value.

The entities has the individual information for each device action. These entities has to be created an inherits from "ControlEntity".

```python
@dataclass
class ConsumptionEntity(ABC):
    """
    Model for a consumption entity. Consumption integrations entities
    should inherit from this class.
    """

    name: str
    consumption_type: ConsumptionType
    device: Device | None
```

An example of integration control entity looks like this:


```python
@dataclass
class HTTPGetEntity(ConsumptionEntity):
    """Model for a HTTP GET consumption entity, inherits from ConsumptionEntity."""

    path: str
```
- The `run` method gets the consumption information and modifies the device consumption and surplus values. Example:

```python
    async def run(self):
        """Indefinitely runs the HTTP GET integration. Every `timeout` seconds, it will
        query the configured entities."""
        logger.info("Running HTTP GET integration...")
        while True:
            for entity in self.entities:
                try:
                    async with self.client.get(entity.path) as response:
                        logger.debug(
                            "Got response from %s: %s. Content: %s",
                            entity.name,
                            response.status,
                            await response.text(),
                        )
                        try:
                            consumption = float(await response.text())
                            if entity.consumption_type == ConsumptionType.SURPLUS:
                                self.core.surplus = consumption
                            elif entity.consumption_type == ConsumptionType.DEVICE:
                                entity.device.consumption = consumption
                        except ValueError:
                            logger.error(
                                "Invalid API response for entity %s", entity.name
                            )
                except (
                    aiohttp.ClientConnectionError,
                    aiohttp.ClientError,
                    asyncio.TimeoutError,
                ):
                    logger.error(
                        "Could not connect to %s from entity %s. Trying again in %ss",
                        entity.path,
                        entity.name,
                        self.__timeout,
                    )
            await asyncio.sleep(self.__timeout)
```
In this example, after a timeout, a petition is made for each device or surplus and value is stored depending on the consumption type.

- If the integration has to perform clean-up tasks the `close` method has to be implemented, example:

```python
    async def close(self):
        """Safely closes the HTTP GET integration"""
        logger.info("Closing HTTP GET integration...")
        await self.client.close()
```




# plato-config

> Configuration management for PLATO rooms and services

## What This Does

plato-config provides Python configuration management for PLATO. It handles loading, validating, and accessing configuration values for rooms, sensors, and the broader PLATO pipeline.

## Install

```bash
pip install plato-config
```

## Modules

### `config.py` — Configuration Loader
Loads PLATO configuration from a JSON file.

```python
from plato_config import PlatoConfig

config = PlatoConfig()            # or PlatoConfig("plato.json")
print(config.agent.name, config.server_port)
```

## License

MIT

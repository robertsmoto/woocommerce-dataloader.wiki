`from log.log import Log`

The logging class is pretty straight forward. It is dependent on the Config class because it uses a config setting to determine output of the debugging level and location of the log file.

```
from config.config import Config
from log.log import Log

conf = Config(settings, config_path)
log = Log(conf)

log.debug(f"message here {variable}") #<-- can toggle output in settings.py file
log.info("Logging message")
log.warn("Warn message here")
log.error("Error message here")
```

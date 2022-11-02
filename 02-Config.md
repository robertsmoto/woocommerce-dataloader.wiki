`from config.config import Config`

The config class is written to accept a config.json file that contains sensitive password-related information and a settings.py file that holds the application settings.

After you instantiate the Config class, both the config.json and settings.py files are combined and available as a python dictionary.
```
from config.settings import SETTINGS

config_path = "/dir/to/config.json"
conf = Config(SETTINGS, config_path) #<-- instantiate the Config class
log_file = conf.conf.get('LOG_FILE', '') #<-- from config.json
debug = conf.conf.get('debugOutput', False) #<-- from settings.py
```

# config.json
You can find /config/example-config.json file. However it is best to locate the final config.json file at /var/wcdataloader/config.json and keep it outside of your source codebase. You can also use an environment variable to change the location when you run the app such as:
```
CONFIG_PATH="/dir/to/config.json" python3 main.py
```
/dir/to/config.py
```
{
  "LOG_FILE": "/dir/to/log/filename.log",
  "SSH_IP": "000.000.000.000",
  "SSH_PORT": "2022",
  "SSH_USER": "username",
  "SSH_PKEY": "/dir/to/.ssh/id_rsa",
  "SSH_R_BIND_A": "000.0.0.0",
  "SSH_R_BIND_P": "5432",
  "SSH_CONN_STR": "db_user@000.000.000.000:2022",
  "WDP_SSH_DEVS": true,
  "WDP_SSH_IP": "000.00.000.000",
  "WDP_SH_PORT": 22,
  "WDP_SSH_USER": "user",
  "WDP_SSH_PKEY": "/dir/to/.ssh/id_rsa",
  "WDP_SSH_R_BIND_A": "000.0.0.0",
  "WDP_SSH_R_BIND_P": 3306,
  "DB_DNAM": "db_name",
  "DB_USER": "db_user",
  "DB_HOST": "localhost",
  "DB_PASS": "db_password",
  "WDP_DB_DNAM": "wordpress",
  "WDP_DB_USER": "mysqladmin",
  "WDP_DB_HOST": "127.0.0.1",
  "WDP_DB_PASS": "wordpress_db_password"
}

```

# settings.py
The settings.py file holds specific application settings, most notably the location of the client and wordpress servers either 'local' or 'remote'. We suggest you keep this file out of your repo and load it manually. This way you can change 'remote' and 'local' settings for each installation. This is especially helpful during development when you would like to test the app from a location that is not the final resting place for the dataloader.

Debug logging, and parallel tasks (py.concurrent.futures) settings can be found here as well.

/config/settings.py
```
SETTINGS = {
    # common
    'debugOutput': False,  # normal=False
    'useThreads': True,  # normal=True
    'numberThreads': 10,  # normal=10

    # server locations
    'wdpLoc': 'remote',  # wordpress 'local' or 'remote'
    'wdpDbt': 'mysql',  # type of database
    'cliLoc': 'remote',  # client 'local' or 'remote'
    'cliDbt': 'psql',  # type of database

    # dirs
    'logDirFile': '/dir/to/wcdataloader.log',
    'cliImgDir': '/share/images',
    'wdpImgDir': '/home/user/uploads/staging',
    'csvFileDir': '/dir/to/csv_files',

    # processers
    'deleteCalcMeta': False,  # normal = False

    # other
    'other1': 100,  # normal = 1
    'other2': 'value',  # normal = 'value'
    'other3': True,  # normal = True
}
```
# requirements.txt
The requirements.txt file is located at /config/requirements.txt. Install the requirements with pip.
```
# <activate your python environment first>
python3 -m pip install -r /config/requirements.txt
```
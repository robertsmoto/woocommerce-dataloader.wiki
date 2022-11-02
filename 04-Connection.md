`from connection.connection import Connect`

The connection class is an interface to interact with the wdp and client database and well as the python subprocess commands, and is smart enough to switch locations based on the settings.py file. The class is dependent on the Config() and Log() classes

```
from config.config import Config
from log.log import Log
from connection.connection import Connect

conf = Config(settings, config_path) #<-- instantiate the Config class
log = Log(conf) #<-- instantiate the Log class
cnx = Connect(conf, log) #<-- instantiate the Connect class

# used to query the wdp database
qstr = "SELECT * FROM products"
n_records, records = cnx.q_db('wdp', qstr) #<-- returns tuple (number_of_records, records_list)

# used to query the client database
qstr = "SELECT * FROM products"
n_records, records = cnx.q_db('cli', qstr) #<-- returns tuple (number_of_records, records_list)

# used to run subprocess commands
cmd_list = ['wp', 'wc', 'product', 'update' ...]
stout, sterr = cnx.subprocess('wdp', cmd_list) #<-- sending commands to the wordpress-woocommerce command line interface

# or other subprocess commands
cmd_list = ['cd', '/home/user/dir', '&&', 'python3', 'main.py' ...]
stout, sterr = cnx.subprocess('cli', cmd_list) #<-- sending commands to the client

```
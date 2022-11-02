Feel free to use this code as a starting point to integrate a custom inventory database with Wordpress-Woocommerce. This code is definitely not a plug-and-play solution, and will take significant development work to integrate into your own solution.

However, it should give you a good running start.

This solution is written in Python and uses the py.subproces package to carry commands to the wp-wc cli. The dataloader can be configured to handle different locations for the wordpress db, client db and dataloader software. In other words each of these components may live at the same location or different locations.

Opting to use the wordpress-cli is a way of overcoming the mystery of how wordpress-woocommerce handles and stores data, which is confusing to say the least.

# Python Version
At the time of this writing, some of the project dependencies were only valid for up to Python 3.8. Double check the project /config/requirements.txt file before installing Python > 3.8.

# CLI Notation
There are two uses of 'cli' in these documents.

The first is an abbreviation of client, or 'cli' which we use to designate a server. Servers are distinguished between wordpress 'wdp' and client 'cli'. You may wish to change client to your actual client name such as ACME 'acm' in the future to avoid the confusion between client 'cli' and command line interface (abbreviated CLI).

The second is CLI which is an abbreviation for command line interface such as the wordpress-woocommerce cli. There may be places in the wiki that provide unnecessary confusion. Apologies in advance.

# Methods
We organized functions into 'methods' directories. For example, you can find a number of .py files in /product/methods. In order to use `from .methods import *` it is necessary to maintain the methods dir `__ini__.py` file. This file should look somethings like this:
```
# the __init__.py file located inside of the methods dir
from . import module1
from . import module2

__all__ = [
  'module1',
  'module2'
]
```
Then you can use the methods like this:
```
from .methods import *

xx = module1.main()
yy = module2.main()
```
The drawback to using this pattern is you must maintain the `__ini__.py` file for each **methods** directory.
The benefit is that your imports are greatly simplified by using `from .methods import *`. Pick your poison.
# Query Strings
We organized query strings into /dir/qstrs/qstrs.py files. We did this to keep the bulk of query strings out of our main codebase. Do it how you like, we found this way useful.

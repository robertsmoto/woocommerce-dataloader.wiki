```from checker.checker import Checker```

A checker is a class very similar to a Procesor(). It uses a separate, more generic dataclass. We created a checker to run independently of processors which operate on a similar ProcessorData() datacass. Checkers run using their own CheckerData() dataclass. So if you need to run a utility that operates independently of Processor() use a Checker. If you are running proceeses on the same set of product data, use a Processor(). Bring them all together in an App().

# NormalChecker(Checker)

This class only runs one method, one function, as shown but could combine a number of independent functions such as checking for orphan data or image cleaning routines.

```
class NormalChecker(Checker):

    def check(self):
        update_status.main(self)
        # archive_variation_orphans
        # archive_wdp_orphans
        # clean_images
        # dedup_images
        # delete_duplicate_skus
        # find_products_wo_images

```
CheckerData needs Config(), Connect() and Log() classes. A Checker() is dependent on a CheckerData() dataclass. It can be used like this:
```
from config.config import Config
from connection.connection import Connect
from log.log import Log
from data.data import CheckerData
from checker.checker import NormalChecker

conf = Config(settings, config_path)
log = Log(conf)
cnx = Connect(conf, log)

cd = CheckerData(conf, cnx, log)
nc = NormalChecker(cd)
nc.Check()
del(nc) #<-- done with it

```
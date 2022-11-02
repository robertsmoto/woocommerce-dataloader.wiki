`from processor.processor import Processor`

Processor is an abstract base class. It is dependent on Config(), Connect() and Log() classes. After a processor class is instantiated, the dependencies are available using self.conf, self.cnx and self.log respectively.

The Processor.process method requires a ProcessorData dataclass and returns the same.

The classes that are Processor subclasses are: Product(Processor), Image(Processor) and Flag(Processor).

In general they would be used like this:
```
conf = Config(settings, config_path)
log = Log(conf)
cnx = Connect(conf, log)

data = ProcessorData
print(f"starting data {data}")

img = Image(conf, cnx, log)
data = img.process(data)
del(img) #<-- img processor is no longer needed

print(f"processed data {data}") #<-- the data lives on ...

```
# Processor - Abstract Base Class
```
class Processor(ABC):

    def __init__(self, conf: Config, cnx: Connect, log: Log):
        self.conf = conf
        self.cnx = cnx
        self.log = log

    @abstractmethod
    def process(self, data: ProcessorData) -> ProcessorData:
        ...
````
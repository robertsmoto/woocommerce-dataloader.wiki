`from data.data import ProcessorData`

The main dataclass used by Processors is the ProcessorData dataclass. It is a data container that can be passed between processors that maintains the validation and processing state of a product between the client and woocommerce.

Instantiating the class is straight forward:
```
from data.data import ProcessorData

pd = ProcessorData()
# now use it simply
print(pd.komplexity) 
```

The built-in attributes for the class:
```
@dataclass
class ProcessorData:
    """Class contains config, connection, logger and data store."""
    err: str = ''

    product_data: list = field(default_factory=list)
    cleaned_data: list = field(default_factory=list)
    tab_pid_group: int = 0
    # 'wdp_id' and 'crud_operation' additionally set on each record

    komplexity: str = 'simple'
    vapr_sku: str = ''
    vapr_id: int = 0
    vapr_operation: str = 'update'
    vapr_quantity: int = 0
    vapr_in_stock: bool = True
    vapr_manage_stock: bool = False

    # master list for main products, both variable and simple
    attributes_list: list = field(default_factory=list)
    # index by sku for variations
    attributes_index: dict = field(default_factory=dict) 

    # for images
    image_data: list = field(default_factory=list)
    info_by_wdppath: dict = field(default_factory=dict)
    wdppaths_by_sku: dict = field(default_factory=dict)
    featured_image: dict = field(default_factory=dict)

    # finished subprocess commands for the cli
    vapr_cmd_lst: list = field(default_factory=list)
    cmd_lst: list = field(default_factory=list)
```